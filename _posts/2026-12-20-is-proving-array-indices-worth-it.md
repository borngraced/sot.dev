---
layout: post
title: "Is Proving Array Indices Worth It?"
description: "Rattle replaces Vec's bounds check with a contract and a handwritten proof. I measured what the branch costs, counted what the proof costs, and made the case for keeping the branch."
image: https://sot.dev/assets/images/is-proving-array-indices-worth-it.png
date: 2026-12-20
category: rust
---

I was looking through Anthropic's [Rattle](https://github.com/anthropics/rattle), a Rust-like language where you write contracts for your functions and the build checks the proofs. One example in its README caught my attention, an accessor from Rattle's `Vec`:

```rust
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

There is no bounds check, since `requires` makes every caller prove `index < length self.now`, where `self.now` is the list the vector holds, and the build fails if any caller can't. Nothing looks at the index at run time, and `#[total]` promises that `at` never panics and always returns.

My first thought was that this is a bounds check with extra steps, since it's the same comparison moved from run time into a proof. To see what the proof buys over a plain `assert!(index < self.len)`, I measured what the check costs in Rust and counted what the proof costs in Rattle. I came away thinking the check is enough for most code, so here's the case for it, including the places where it loses.

![They're the same picture: assert!(i < len) and requires { i < len }](/assets/images/bounds-check-same-picture.jpg)

## What the branch costs

Usually nothing, because LLVM removes it. I compiled a few loops with rustc 1.99.1 at `-O` on my Mac (arm64) and counted the `panic_bounds_check` calls left in each:

```rust
// One check up front, none inside the loop.
let s = &v[off..off + n];
for i in 0..s.len() {
    total += s[i];
}

// No index at all: the iterator carries the bound.
let total: u64 = v.iter().zip(&w).map(|(a, b)| a * b).sum();

// A ring buffer with a stored mask: slice once, and the loop is check-free.
let buf = &r.buf[..=r.mask];
for k in 0..n {
    total += buf[(head + k) & r.mask];
}
```

Linear scans, fixed windows, two slices walked together and masked rings all come out with no check inside the loop, though the ring needs the re-slice: index `r.buf` directly and the check stays, even with `assert!(r.mask < r.buf.len())` in front of the loop. You have to know the trick, and nothing tells you when you've missed it.

What's left is a loop like binary search, where the index comes out of arithmetic that LLVM can't follow. Calling `binary_search` or `partition_point` avoids it, because the standard library already removed it, so the check only survives in the search you write yourself.

So I benchmarked the binary search, the best case for removing the check, against the same loop with `get_unchecked`. Both compile to branchless loops, so the only difference is one compare and one branch that is never taken, per step:

| Elements | Checked | Unchecked |
|---|---|---|
| 1,000 | 9.1 ns | 8.0 ns |
| 1,000,000 | 46 ns | 40 ns |
| 64,000,000 | 300 ns | 240 ns |

That's 2 million random lookups per size, and the numbers held when I swapped the order the two versions ran in. The check costs about 15% here, which is more than I expected and the strongest argument for the contract. It's one compiler version on one machine, though, so treat it as a rough number.

![Surprised Pikachu: a bounds check is basically free, and my binary search without one is 15% faster](/assets/images/bounds-check-pikachu.jpg)

Rust already handles this case without a proof, since inside the loop of `slice::binary_search_by` the standard library reads with `get_unchecked(mid)` under this comment:

```rust
// SAFETY: the call is made safe by the following invariants:
// - `mid >= 0`: by definition
// - `mid < size`: `mid = size / 2 + size / 4 + size / 8 ...`
```

That's the same argument Rattle's proof makes, written for a reviewer instead of a checker. If the profile shows the check in your own hot loop, you can do the same: one `unsafe` line and a comment, and since Rust 1.78 `get_unchecked` still checks the index in debug builds. Everywhere else, keep the branch.

## What the proof costs

Rattle's guide is honest about this: code that uses raw pointers "needs a handwritten proof in separation logic, which is much more work." `at` is one line of code, but its proof, in [`proofs/Methods.antt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/vec/vec/proofs/Methods.antt), is 54 lines. It opens the vector's ownership, reads the header, shows that `index` is below the length, shows that `buffer + index` is in bounds and initialised, and ties the returned reference to element `index` of the model.

That's before anyone calls it, because every caller then carries its own proof obligation, every loop needs an invariant and a termination measure in `proofs/Invariants.antt`, and the type needs an `Owns` impl that says how the raw buffer decodes into the list the contracts talk about. If any of those specs is wrong, the proof proves the wrong thing with full confidence. A bounds check, by comparison, is one line that you get for free when you write `v[i]`.

![Drake turning down 54 lines of separation logic to delete one branch, and approving v[i]](/assets/images/bounds-check-drake.jpg)

## A runtime index still needs the comparison

When the index comes from a user, no proof can know it's in range, so the comparison has to happen at run time, and with a contract you write it yourself before the call:

```rust
fn handle(v: &Vec<u64>, index: usize) -> Result<u64, OutOfRange> {
    if index < v.len() {
        Ok(*v.at(index))   // the proof uses the branch condition
    } else {
        Err(OutOfRange)
    }
}
```

In Rust that's `v.get(index).copied().ok_or(OutOfRange)`, and failure is already a value. The usual argument for the contract here is that you can't forget the check, but in Rust you can't forget it either, since `v[i]` always checks. The contract only stops you forgetting a check that it removed in the first place.

## Where the contract wins

A bounds check can't tell you the right element came back, and this body passes every bounds check you can write:

```rust
assert!(index < self.len);
unsafe { &*self.buffer.as_ptr() }   // always returns element 0
```

`ensures { specs.IsAt self.now index result.now }` rejects it, and that's what most of those 54 lines are for. The same goes for an off-by-one that stays in range, which a bounds check never sees.

In Rust, though, you don't write this body, since it's `Vec`'s `Index` impl, written once in the standard library, and `v[i]` is safe code that can't return the wrong slot. A test calling `at(1)` would also catch the element-0 bug, so the proof's real advantage is that a test covers the inputs you thought of while the proof covers all of them.

The contract also makes the binary search free, since in Rattle `v.at(mid)` inside the loop costs nothing at run time, because the loop invariant `hi <= length v.now` and the condition `lo < hi` already prove `mid` is in range. Rust gets there with `unsafe` and a comment that reviewers check and the compiler doesn't.

And Rattle has a reason of its own to care: there is no unwinding, so a panic kills the process with `SIGILL`. Proving that a function can't panic is worth more when a panic is that blunt.

## Where I land

| | Bounds check | Rattle contract |
|---|---|---|
| Writing it | Free with `v[i]` | `requires`, `ensures`, a model, and a proof per caller |
| Index from input | One comparison | The same comparison, which you write |
| Regular loops | Usually removed by LLVM | Free |
| A search you write yourself | One branch per access, ~15% in my test | Free |
| Wrong element returned | Not caught | Caught, if the spec is right |
| Proof of the one-line accessor | None needed | 54 lines of separation logic |

If the goal is to delete the branch, the trade is bad, because most branches are already gone, the ones left cost a few nanoseconds, and Rust lets you remove a hot one with a line of `unsafe` and a comment. If the goal is a program that provably returns the right answer, then you're verifying anyway, and removing the bounds check comes along for free. That's a good reason to use Rattle, and removing a branch on its own isn't.
