# Compositional Co-design under Uncertainty, and Its Links to Control Architecture Theory

Autonomous systems are built from layers that different experts design, and a choice made in one layer constrains the others.
Co-design models each component as a design problem, a monotone relation between the functionalities it provides and the resources it requires, and computes the trade-offs of a system from those of its components.
In a layered control architecture, each layer is a design problem that trades the accuracy it delivers to the layer above against the sampling rate, computation and power it requires.
This talk presents three advancements in co-design, each linked to control architecture theory.
The first describes trade-offs by polyhedra, so that a query on a whole system is one multi-objective linear program.
The second chooses which expensive component to evaluate next, such as a controller known only through closed-loop simulation, by propagating optimistic bounds through the system.
The third advancement, detailed in the talk, models uncertainty as a distribution over trade-offs.
Point-wise probabilities of feasibility compose but give conservative answers.
Random design problems on quasi-measurable spaces compose, answer point-wise questions and contain deterministic design as a special case.
The same model yields decisions that adapt to observations.
In a case study on drone design, such decisions lower the expected cost, although the worst-case cost can rise.
