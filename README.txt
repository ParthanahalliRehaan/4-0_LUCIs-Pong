# LUCIs-Pong

**A small 2D Pong game built from scratch using C++20 and OpenGL.**

LUCIs-Pong is a learning project focused on understanding how game engines work internally by building the fundamental systems required to run a simple 2D game.

Instead of using an existing game engine or framework, we will implement our own rendering system, game loop, input handling, object management, and basic physics.

The goal is not just to make Pong playable, but to understand the engineering behind the systems that make games work.

---

## Project Goals

- Understand the fundamentals of C++ game programming.
- Learn how OpenGL renders graphics.
- Build a basic rendering system from scratch.
- Understand the game loop and application lifecycle.
- Implement keyboard input handling.
- Create game objects using C++ classes and composition.
- Implement basic 2D physics and collision detection.
- Understand how different engine systems communicate.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++20 | Main programming language |
| Visual Studio 2022 | IDE |
| MSVC | C++ compiler |
| CMake | Build system |
| OpenGL 4.5 Core | Graphics API |
| GLFW | Window creation and input handling |
| GLAD | OpenGL function loading |
| GLM | Mathematics and vector operations |
| GLSL | Shader programming language |
| Git & GitHub | Version control |
| RenderDoc | Graphics debugging |
| CMake FetchContent | Dependency management |

## Project Structure

```text
LUCIs-Pong/
│
├── CMakeLists.txt              # Main CMake build configuration
│
├── Dependencies/               # Third-party dependencies
│
├── Source/
│   │
│   ├── Core/                   # Core application systems
│   │
│   ├── Platform/               # Window and platform-related systems
│   │
│   ├── Renderer/               # OpenGL rendering systems
│   │
│   └── Game/                   # Pong gameplay implementation
│
├── Assets/
│   │
│   └── Shaders/                # GLSL vertex and fragment shaders
│
├── Docs/                       # Development notes and documentation
│
├── Build/                      # Generated build files (Git ignored)
│
└── README.md                   # Project documentation
```

## Development Roadmap

The project is divided into six phases, covering approximately 20 development sessions.

### Phase 1: Foundation & Window

**Days 01–03**

| Day | Implementation | Expected Result |
|---|---|---|
| 01 | Project setup, CMake, dependencies, Git | Compiling project |
| 02 | GLFW window and OpenGL context | Window opens |
| 03 | GLAD initialization and OpenGL setup | OpenGL initialized |

**Concepts:** Compilation, linking, libraries, headers, entry point, OpenGL context.

### Phase 2: Rendering Engine

**Days 04–07**

| Day | Implementation | Expected Result |
|---|---|---|
| 04 | First triangle using OpenGL | Triangle rendered |
| 05 | Vertex and fragment shaders | Understand shader pipeline |
| 06 | Rectangle rendering | Render 2D rectangles |
| 07 | Basic Renderer class | Reusable rendering system |

**Concepts:** GPU, rendering pipeline, vertices, buffers, shaders, draw calls.

### Phase 3: Core Engine

**Days 08–10**

| Day | Implementation | Expected Result |
|---|---|---|
| 08 | Game Loop | Continuous execution |
| 09 | Time and Delta Time | Frame-independent updates |
| 10 | Input System | Keyboard input working |

**Concepts:** Application lifecycle, update, render, frame rate, events, input polling.

### Phase 4: Game Objects & Movement

**Days 11–13**

| Day | Implementation | Expected Result |
|---|---|---|
| 11 | Transform and Game Objects | Paddle and ball objects |
| 12 | Paddle movement | Two-player controls |
| 13 | Ball movement and velocity | Moving ball |

**Concepts:** OOP, classes, composition, vectors, position, velocity.

### Phase 5: Custom Physics Engine

**Days 14–17**

| Day | Implementation | Expected Result |
|---|---|---|
| 14 | Physics foundations | Position, velocity, acceleration |
| 15 | Collision Detection | Detect paddle and wall collisions |
| 16 | Collision Resolution | Respond to collisions |
| 17 | Physics integration | Complete Pong physics |

**Concepts:** AABB collision, vectors, reflection, collision response, simulation timestep.

### Phase 6: Game Logic & Completion

**Days 18–20**

| Day | Implementation | Expected Result |
|---|---|---|
| 18 | Scoring System | Player scores |
| 19 | Game States and Restart | Start, playing, game over, restart |
| 20 | Testing and Polishing | Playable LUCIs-Pong |

**Concepts:** Game states, gameplay logic, debugging, testing, software organization.

---

## Daily Development Schedule

**Daily commitment: Approximately 2 hours.**

| Time | Activity |
|---|---|
| 20 minutes | Understand the day's concepts |
| 25 minutes | Design the system and discuss its architecture |
| 60 minutes | Implement the system independently |
| 15 minutes | Test, debug and explain the implementation |

### Development Rule

Never move to the next development session simply because the allotted time has passed.

Move forward when:

1. The expected result works.
2. The implementation makes sense.
3. You can explain how the system works internally.
4. You understand how it connects to the rest of the project.

Understanding the implementation matters more than finishing the roadmap quickly.

---

## Final Expected Result

By the end of the project, LUCIs-Pong should contain:

- A working GLFW window.
- An initialized OpenGL rendering context.
- A custom OpenGL renderer.
- GLSL shaders.
- Two independently controlled paddles.
- A moving ball.
- Basic 2D collision detection and resolution.
- A scoring system.
- Start, playing, and game-over states.
- A restart mechanism.

The final result should be a small, playable two-player Pong game.

## What This Project Should Teach

Beyond the playable game, the project should provide practical experience with:

- C++ application architecture.
- Graphics programming fundamentals.
- OpenGL and GPU communication.
- Game loop architecture.
- Input processing.
- Object-oriented design and composition.
- Vector mathematics.
- Basic physics simulation.
- Collision detection and resolution.
- Modular code organization.
- Build systems and dependency management.
- Debugging and testing.

## Project Philosophy

**Build to understand, not just to finish.**

Every system should be implemented with an understanding of why it exists, what responsibility it has, and how it communicates with other systems.

LUCIs-Pong is the first step towards understanding and eventually engineering complete game engines using C++.

---

**Project:** LUCIs-Pong  
**Language:** C++20  
**Graphics API:** OpenGL 4.5 Core  
**Development Environment:** Visual Studio 2022  
**Estimated Development Time:** 20 sessions × 2 hours  
**Status:** In Development