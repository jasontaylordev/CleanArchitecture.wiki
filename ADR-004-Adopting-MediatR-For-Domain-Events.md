## Title
ADR 003: MediatR.Contracts reference in Domain

## Status
Accepted

## Context
Clean Architecture requires the Domain layer to be free of external dependencies so that the domain model can evolve independently of frameworks and infrastructure. However, domain events need to integrate with MediatR's pub/sub system, which is used in the Application layer to dispatch events after `SaveChangesAsync`.

`BaseEvent` must satisfy MediatR's `INotification` marker interface for this to work.

There are two options:

1. **Reference `MediatR.Contracts`** — a tiny, implementation-free package containing
   only `INotification` (and a handful of related interfaces). Domain events inherit from
   `BaseEvent : INotification` directly.

2. **Define a local marker interface** — e.g. `IDomainEvent`, and map it to `INotification`
   in the Application layer via an adapter or wrapper before publishing through MediatR.

## Decision
Reference `MediatR.Contracts` in the Domain project.

The package contains no implementation — only interface definitions. It has no transitive
dependencies and is stable across MediatR major versions. The coupling is intentional and
low-cost: it lets domain events be first-class MediatR notifications with no adapter layer,
keeping the Application layer simpler.

## Consequences
- **Domain.csproj** has one NuGet dependency (`MediatR.Contracts`).
- Domain events are directly publishable via `IMediator.Publish()` in Application with no
  conversion step.
- If MediatR is ever replaced, `BaseEvent` and one package reference change — a single,
  contained update.
- The "zero NuGet dependencies" ideal is intentionally relaxed in favour of simplicity.
