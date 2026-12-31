# Changelog

## [0.8.4](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.8.3...handoff_machines/v0.8.4) (2026-12-31)


### Bug Fixes

* **deps:** raise the lease-machines floor to 0.8.1 and the offset-machines floor to 0.6.1 ([9f50346](https://github.com/seuros/handoff_machines/commit/9f50346c5bec4ad71f198896e85c09da31325436))
* **deps:** require lease-machines 0.8 and matryona-machines 0.7 ([9275266](https://github.com/seuros/handoff_machines/commit/9275266cf5501d35acc9bec3b9b10253bb7b3526))
* **deps:** require magnus 0.10 and matryona-machines 0.8 ([a07e547](https://github.com/seuros/handoff_machines/commit/a07e547e1eb878435b3e05115ff8c6f8a78db4b9))

## [0.8.3](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.8.2...handoff_machines/v0.8.3) (2026-11-16)


### Bug Fixes

* accept every instant the gem returns ([5eab924](https://github.com/seuros/handoff_machines/commit/5eab9242935b9329d0a91c1a21e7ba201cf0d12d))

## [0.8.2](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.8.1...handoff_machines/v0.8.2) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([2480564](https://github.com/seuros/handoff_machines/commit/2480564c1c1223dfdbe5e953eccb818ecab11cf9))

## [0.8.1](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.8.0...handoff_machines/v0.8.1) (2026-11-16)


### Bug Fixes

* Status::new refuses tokens no fence or abort could admit ([97b04ef](https://github.com/seuros/handoff_machines/commit/97b04efdfaa2a470d3644601e5e61e9ac21700ff))

## [0.8.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.7.0...handoff_machines/v0.8.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* generation is nil before the first, restored takes nil

### Features

* generation is nil before the first, restored takes nil ([837a82b](https://github.com/seuros/handoff_machines/commit/837a82bdf67ebfbe64e9e63eaaa8dd6f7d0dda2a))

## [0.7.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.6.1...handoff_machines/v0.7.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* read handoff recipients and actions with symbol_or_fields and tokens with own_or_sibling

### Features

* read handoff recipients and actions with symbol_or_fields and tokens with own_or_sibling ([b5693d0](https://github.com/seuros/handoff_machines/commit/b5693d06886fa5e4ce7ee93aeab3399f5014d935))

## [0.6.1](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.6.0...handoff_machines/v0.6.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 with which for action classes and lazy exact-field messages ([82c7f52](https://github.com/seuros/handoff_machines/commit/82c7f523249e43937a7c4367a8be1ab25c34784b))

## [0.6.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.5.0...handoff_machines/v0.6.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2 and name every hook's real field

### Features

* adopt matryona-machines 0.2 and name every hook's real field ([fcee7fe](https://github.com/seuros/handoff_machines/commit/fcee7fef7c1c8dee5e5ec4908969130ea304ace6))

## [0.5.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.4.0...handoff_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* private validated fields, refuse bare :resume and a drain at its quiesce point, exact-class reads, clone-then-keep acks

### Features

* private validated fields, refuse bare :resume and a drain at its quiesce point, exact-class reads, clone-then-keep acks ([ff05be6](https://github.com/seuros/handoff_machines/commit/ff05be61aedb4e27ac599d94d8ee2d28afb7b308))

## [0.4.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.3.0...handoff_machines/v0.4.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* converted to the fleet conventions. One exhaustive Refusal per crate, Result from every operation that can refuse, a refusal changes nothing, provable idempotent repeats are honoured, Ruby mirrors the core. No compatibility aliases. Requires lease-machines >= 0.4. Ruby takes a token by its raw reader; a bare Integer is a TypeError.

### Features

* fencing tokens are scoped values; a token of another scope is Unknown before anything else is read ([77e57ef](https://github.com/seuros/handoff_machines/commit/77e57ef727f205497d89171dd03db9f2aa6578aa))

## [0.3.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.2.0...handoff_machines/v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* handles are issued through periscope-machines. Every instance can be built with a scope; a handle from another scope is refused before any lookup; all handle kinds of an instance share one sequence; resumed restores the sequence after a restart. restored(limits, scope, last_generation) returns an Option.

### Features

* scope ticket generations through periscope-machines; restored takes the scope and refuses a saved generation from another scope ([978b653](https://github.com/seuros/handoff_machines/commit/978b653d386062d925d002370930bf09d2d2dbf8))

## [0.2.0](https://github.com/seuros/handoff_machines/compare/handoff_machines/v0.1.1...handoff_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats only when provable, Duration time, Ruby mirrors the core. No compatibility aliases. Requires offset-machines >= 0.3. A replay with a different payload is Mismatch; the Ruby class is Handoff and takes Limits.

### Features

* every acknowledgement answers Result&lt;Acked, Refusal&gt;, honouring recorded repeats as Duplicate ([9d6f347](https://github.com/seuros/handoff_machines/commit/9d6f3472e5c84fd887d87eb4b9aa05b482ffd1e1))

## [0.1.1](https://github.com/seuros/handoff_machines/compare/handoff_machines-v0.1.0...handoff_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([acfda8e](https://github.com/seuros/handoff_machines/commit/acfda8e11b70570a4728955c14a04bc31d5cbba3))
