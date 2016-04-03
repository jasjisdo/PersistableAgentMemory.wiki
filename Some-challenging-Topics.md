## 1. Persistence definition of agent memory

I collect a few ways how to do this:

1. Create a JPA 2.1 XML definition for AgentMemory.
2. Create specific class called _PersistableMemory_ and use a converter.

- **Benefits of way 1:**
  - No extra class is needed.
- **Downsides of way 1:**
  - Not very intuitive (compared with annotations)

- **Benefits of way 2:**
  - I can use annotations in _PersistableMemory_.
- **Downsides of way 2:**
  - converter maybe cause performance issues.