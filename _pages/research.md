---
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

I study how humans and autonomous systems work together, and how we can build autonomous systems that are better teammates. I treat the human as a component of the engineering system: not a disturbance to reject, but a teammate whose perception and decisions can be modeled, predicted, and used. My work combines control theory, system identification, and stochastic modeling with cognitive science, and I test it in shared-autonomy driving studies with human participants.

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
