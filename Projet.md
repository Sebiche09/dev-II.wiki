# Cahier des charges du projet
## Project Specification - 3D Ant Colony Simulation
### 1. Introduction
- 1.1 Context

    Mr. Fourmillion is an ant enthusiast working at a museum. He wants to develop a 3D ant colony simulation application. This application should allow for the creation and management of an ant colony with configurable parameters, such as adding ants, galleries, food, etc. Our program has been carefully designed to accommodate and inspire a wide range of individuals, non-professional and experts alike will be able to use it easily.

- 1.2 Objective

    The goal of this project is to design and develop a Python application capable of simulating a 3D ant colony. The simulation should provide a realistic and interactive environment. The ants should exhibit autonomous behavior through artificial intelligence (AI) algorithms and adhere to traditional roles within the colony (workers, queen, etc.).
    
    The program aims to help the customer understand their ants and therefore act accordingly. Understanding the behavior of ants will allow the customer to adapt settings in their environment. It will also allow the user to know what it is not recommended to do to maintain the survival of the ants studied

### 2. Functional Specifications
- 2.1 Minimum Viable Product (MVP)

    The MVP for our project includes:

    >Placing an ant in a filled square, representing the initial environment.
Implementing a clock to keep track of the passage of time.
Each day, ants have a chance to die and collect food.
Allowing ants to move and dig automatically, but without accounting for gravity.
The absence of a graphical user interface (GUI). The code should be launched with parameters.
Allowing the client to interact with the number of ants and the amount of available food.

- 2.2 Colony Simulation

    3D Environment: 
    >The application should present a 3D simulation of the ant colony with a graphical user interface.

    Adding Ants: 
    >Users should be able to add new ants to the colony. There will be a diverse array of ants, each catering to the specific needs of the queen. A 
particular type of ant, dictated by the hierarchy, will emerge when the larva reaches maturity.

    Galleries and Food: 
    >Users should be able to create galleries and distribute food in the environment.

    Ant AI: 
    >Ants should be equipped with AI algorithms to enable them to move, search for food, interact with the environment, and fulfill their specific roles.
We have chosen to implement a basic AI in our simulation to enhance fairness. By providing ants with a simple AI, they gain the ability to make individual choices, promoting a more nuanced and varied behavior compared to a uniform algorithm applied to each ant. The aim of this approach is to isolate the behavior of each ant within the program, allowing for a more realistic and dynamic simulation where each ant can respond autonomously to its environment.

    Ant Roles: 
    >Ants should adhere to their roles within the colony (workers, queen, etc.) with role-specific behaviors. For instance, workers are dedicated to tasks such as construction, food collection, and other essential activities. The queen, on the other hand, ensures reproduction and the colony's long-term survival. The specialization of roles enhances efficiency and guarantees the prosperous survival of the community as a whole.

    Pheromones: 
    >Ants should emit pheromones to communicate with each other and mark paths. This chemical communication system plays a pivotal role in the cohesion and organization of the colony. As ants move about their environment, they release pheromones, leaving a trail that can be followed by other members.This allows other ants to find their way back to food or simply return to the nest.
- 2.3 Time Management

    Clock: 
    >The application should implement a clock to track the passage of days in the simulation.

    Probability of Death: 
    >Each day, ants should have a probability of dying, simulating the natural life cycle of ants.

    Finding Food: 
    >Each day, there should be a probability for ants to find food.

    Time Acceleration: 
    >Users should be able to accelerate the passage of time to observe the colony's evolution at different speeds.

### 3. Programming Language

The project will be developed using the Python programming language.

### 4. Agile Planning

The project will follow an agile development methodology, allowing for iterative iterations and continuous adjustments based on client needs.

### 5. Technical Constraints

The application must be compatible with common operating systems (Windows, macOS, Linux).
The Python libraries and modules used must be well-documented.

### 6. Monitoring and Validation

We plan to collaborate closely with the client, seeking expert input to refine and enhance the simulation program. Our goal is to assist the client in developing a program that aligns seamlessly with their expectations, ensuring a tailored and effective solution.

### 7. Conclusion

This project specification outlines the requirements for a 3D ant colony simulation. The MVP includes a basic simulation with a single ant, a clock, time management, and minimal interactions. The project will be executed by the "2TL2-6" group over a 7-week period, following an agile methodology for flexibility.

***

# Implémentation et démo du MVP du projet

La MVP de notre projet consistera à placer une fourmi dans un carrée plein.
Une horloge sera mise en place pour voir le temps qui passe et ,chaque jour, la fourmi aura une chance de mourir et de récupérer de la nourriture.
La fourmi avance et creuse toute seule mais elle n'est pas envore soumise à la gravité.
Le client pourra intéragir avec le nombre de fourmi et la quantité de nourriture à disposition.

# Analyse du projet - Diagrammes d'architecture et de classes
# Projet : Spécifications de méthodes et de classes
# Planification et organisation du projet
# Projet : Incrément fonctionnel