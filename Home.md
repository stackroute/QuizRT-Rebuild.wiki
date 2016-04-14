# QuizRT - Rebuild

The main intent is to build QuizRT to accomplish the following goals:

1. Separate the core components of QuizRT into a set of collaborating microservices. These include:
    1. Users and session Management
    1. Players
    1. Quiz Delivery/Bank
    1. Game Delivery - matches people and questions into games within a topic or tournament
    1. Analytics - Gatherer, computing
    1. Badge, Level management
    1. Topics Management, including all analytics for a topic
1. Demonstrate Horizontal and JIT scalability using Microservices
    1. Implement ability to automatically scale on demand using docker
    1. Common session management and scale
1. Build a new set of front ends
    1. Person profile
    1. Tournament pages
    1. Topics and games
    1. Game player
    1. Analytics
1. Build Security
    1. Tight session management around web sockets, needs a middleware that separates the models from the sockets
    1. Javascript on the client-side
        1. Cannot see correct answer option using inspector
        1. Cannot modify score calculations
        1. Obfuscated Javascript
1. Build Autoplaying Bots
    1. These compete players if realtime players are not there.
    1. Bots are standalone services - they play using the socket APIs.
    1. They guess answers at random, and at a random time interval.

## Development Steps:

1. Re-design the front ends for the quiz players, tournament mode, people profiles with badges and levels, building this using React and Material, completely Data Driven
1. Implement the microservices using express, node and Mongo / Mongoose, along with a robust test suite validating the service implementation.
1. Create React based client and wire to the backend.