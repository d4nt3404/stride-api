\# Stride API



ASP.NET Core 8 Web API built with Clean Architecture.



\## Architecture

Four-layer structure: Domain → Application → Infrastructure → API.

Each layer is a separate project. Dependencies only flow inward.



\## Service Lifetimes (DI)

Services registered as Scoped by default — prepares for EF Core 

DbContext compatibility. InMemoryTaskRepository is intentional: 

swapping to SQL requires one line change in Program.cs.



\## Built in sessions

Each commit maps to a concept. See commit history for progression.

