---
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

I study how humans and autonomous systems work together, and how we can build autonomous systems that are better teammates. I treat the human as a component of the engineering system: not a disturbance to reject, but a teammate whose perception and decisions can be modeled, predicted, and used. My work combines control theory, system identification, and stochastic modeling with cognitive science, and I test it in shared-autonomy driving studies with human participants.

<figure>
  <img src="/images/research-shared-autonomy.png" alt="Three control loops. In manual control, a human perceives the plant state and acts on the plant. In autonomous control, a computer does the same. In shared autonomy, the human and the computer observe each other, and their control inputs are blended into one team input to the plant. An arrow asks how the human's perception and action change between the first case and the third.">
  <figcaption>My work examines how human behavior changes in reaction to working with an autonomous teammate.</figcaption>
</figure>

A person working with an autonomous system makes decisions at three levels: the _strategy_ they choose, the _tactical behavior_ that carries it out, and the _moment-to-moment actions_ they are taking right now. My research starts with action, where a model of the human can be tested directly against data, and builds upward.

How does a person act, and what changes when autonomy joins in?
======
The steering angle a driver chooses is the output of a dynamical system: visual information goes in, and an action comes out. If we can model that system accurately, the driver's actions tell an autonomous teammate what the driver perceives.

**Learning from what the human sees.** In the [human-as-advisor architecture]({{ base_path }}/publication/2023-05-31-human-as-advisor-in-the-loop-for-autonomous-lane-keeping), the human suggests a control action, and the autonomous system uses a model of the human to infer the vehicle state that person must be perceiving. That inference becomes one more sensor measurement, combined with the camera and speedometer in a Kalman filter. When conflicting lane markings hide the true lane center, the vehicle centers itself with the human's input and fails to do so without it.

**Building a better model of the driver.** Human-as-advisor needs a steering model that is both accurate and simple enough to run online. My [generalized two-point visual control model]({{ base_path }}/publication/2024-06-06-generalized-two-point-model) extends an accepted cognitive science model of steering and reduces modeling error by 85%. Used for state estimation with ambiguous lane markings, it gives lateral position estimates with under 0.25 m error on average across participants. This paper was a finalist for the Best Student Research Award at the 2024 Modeling, Estimation, and Controls Conference.

**Finding out what sharing control changes.** A model of a person driving alone is not a model of a person driving with an autonomous teammate. I showed that [steering behavior changes when the human no longer directly controls the vehicle]({{ base_path }}/publication/2024-06-07-analysis-of-human-steering-2024-CPHS), and that models built for human-in-control driving stop predicting it. The next study found the structure in that change: over 150 runs with 5 drivers and 3 levels of autonomy, drivers adapted so that [the _team's_ combined steering]({{ base_path }}/publication/2025-IAV-Control-Blending) follows the generalized model, with an added bias term for drivers who do not steer to the exact lane center. The human regulates the team, not only their own input.

How does a team make tactical decisions?
======
Tactical behavior covers decisions such as when to change lanes to avoid an obstacle. These decisions are harder to model than steering, and harder to score: a team can avoid the obstacle and still work together badly.

My work on [human-autonomy teaming in obstacle avoidance]({{ base_path }}/publication/2025-SigSimPADS-obstacle-avoidance) proposes a study in a realistic, rich environment, with metrics for the performance of the team as a whole. It also proposes a test of the simulation itself: how well can programmed human behavior, based on validated cognitive science models, imitate human participants? The answer determines how much we can learn about a team before putting people in it.

How do people and autonomous systems share a strategy?
======
Strategy is the choice of route, or of the method used to address a problem. It matters most when one person works with many robots and cannot direct each action. As a postdoctoral research fellow in the University of Michigan Robotics Department, I study multi-agent human-robot interaction for manufacturing and construction in space, including multi-robot repair of lunar landing pads.

Sensing and control beyond the vehicle
======
The same estimation and control tools apply wherever an autonomous system must act on imperfect information. With collaborators, I have worked on [using acoustic signals to estimate torch-to-bead distance and close the control loop]({{ base_path }}/publication/2025-SFF-WAAM-Acoustic) in wire arc additive manufacturing, and on sensor fusion for detecting faults and anomalies in autonomous drilling for planetary exploration.

Future Directions
======
My future work will study human-autonomy teams in complex dynamical systems where failures cost lives, yet autonomous system design and training cannot anticipate every scenario. These are the settings where human expertise and intuition are essential to the team.

**Driving at the edge of performance.** Standard driver models assume conditions that do not hold when a car is drifting, racing, or exploring off-road, or when a crewed or teleoperated vehicle is crossing the Moon or Mars. In these scenarios, slip angles are nonzero, traction and gravity vary, and data is sparse, expensive, or dangerous to obtain. I will use driving simulators to learn how humans experience, react to, and work with shared autonomous controllers in these conditions, then build controllers that work with the human at the limits of vehicle performance and demonstrate them on real vehicles.

**Assistive devices that understand intent.** I will extend my models of human dynamical behavior beyond the vehicle, to devices such as walking aids. These devices will combine multi-modal intent detection with models of the task, such as walking over uneven ground or down a ramp, so that they can assist the person, monitor how the task is going, and correct their own actions.

**Teammates that learn from human expertise.** In unstructured, highly uncertain environments, human-robot teams often currently perform worse than either partner alone. My lab will build autonomous teammates that learn from human tactical and strategic decisions in settings such as healthcare and space exploration. We will also develop nonverbal methods for human-autonomy communication, so that teammates can share information quickly even where speech is impossible, and so that the autonomous partner can recognize when a person is under high stress and needs more help.

**Provable safety and compliance.** Before my PhD, I practiced law, including statutory and regulatory analysis for complex technologies. My lab will combine that background with control theory to develop provable methods that enforce safety regulations and policy directly on autonomous systems. This is especially urgent in manufacturing, where people regularly work beside robots capable of causing serious injury. The goal is to address societal impact, regulation, and policy within the research, rather than after deployment.
