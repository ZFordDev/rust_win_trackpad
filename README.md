# rust_win_trackpad

A temporary Rust crate to help fix precision touchpad scrolling on Windows.

## Where things stand

The native session, window hook and timer pump are in, along with the small
gesture API and optional egui 0.37 adapter. Windows handles the momentum.

The [small API guide](docs/api.md) covers attachment, input delivery and cleanup.
The [hookup notes](docs/egui.md) show the two places an app needs to call it.
I've tested the standalone diagnostic with stock egui, eframe and winit, and
the initial results look promising on my Dell Latitude 5520 with continuous
repaint OFF. I'm still testing the behaviour, and other devices need testing too.

The short [findings and release notes](docs/findings.md) cover what passed and
what's still open. This first version requires Rust 1.95.

> [!NOTE]
> **Status: Archived (against my better judgment)**
>
> Someone pushed a quick band-aid fix to `egui`, the issue got closed, and that's what's shipping in the next release. Turns out "good enough to close the ticket" beats "actually solving the underlying Win32 input problem" so here we are.
>
> Rather than torch all the Win32, `qtbase`, `winit`, and `egui` digging I did to build a proper fix, I'm leaving this archived as a monument to over engineering a tiny edge case. If the upstream workaround inevitably falls over for someone and there's actual interest in doing it properly, I'll dust it off. Until then, enjoy the band-aid.

## Why does this exist?

The basic problem is that `winit` doesn't reliably expose everything needed to properly handle Windows precision touchpad scrolling.

It's such a niche problem that creating an entire crate for it seems a little ridiculous, but here I am, neck deep into investigating and fixing one tiny scrolling issue...

The original investigation started with Qt's `qtbase` implementation. Testing was then carried out using PySide6, which actually uses a different Qt version from the source I was inspecting.

Interestingly, newer Qt implementations have introduced a dedicated precision touchpad handling section alongside their legacy scrolling implementation. That suggests this isn't exactly a new problem.

## Why not just fix egui?

Good question!

Technically, we could implement the workaround directly in `egui` and `eframe`, but doing so would introduce a considerable amount of Windows-specific code.

I didn't particularly want to dump all of that on Emil and the egui maintainers.

Instead, I went further upstream to `winit`, which already has a surprising amount of the infrastructure needed to implement the fix.

Almost like that's what it was designed to do. Haha.

The problem is that upstream changes aren't guaranteed to be accepted.

`winit` makes it clear in its contributing guidelines that larger changes can face considerable scrutiny, which is fair enough. Maintaining a cross-platform windowing library is no small task.

But I also need this issue fixed across several of my own applications, regardless of whether a future upstream PR is accepted.

**And so here we are.**

An entire crate to address one very specific Windows scrolling problem, with the hope that one day somebody upstream will take the workload off my hands.

## The long-term plan

Ideally, this repository becomes obsolete.

The preferred solution is proper support upstream in `winit`, followed by the necessary integration in `egui`.

Until then, this crate exists as a practical workaround for applications that need better Windows precision touchpad handling.

I don't intend to turn this into a massive input-handling framework. The goal is to solve the problem, keep the implementation focused, and eventually retire it if upstream support makes it redundant.

## Issues and feedback

If you encounter a problem, please open an issue.

I'll investigate what I can, and where appropriate, pass findings or potential improvements upstream to `winit` and `egui` as that work progresses.

No promises that every device will behave perfectly, but I'll do what I can.

---
