# UNDER CONSTRUCTION
## Introduction 

For the last example, we proposed a control method with a feedback PID controller that properly stabilized the pendulum at an almost horizontal position. While this feedback controller has a very low amount of steady state error (1 x 10^-6), fast responses haven't been obtained because effective control is achieved by the integral feedback that accompanies a time delay necessary for error accumulation. Notice how when running the simulation with the controller, the pendulum hesitates a bit at the horizontal position. 



To improve this response, we can use a concept called feedforward compensation.

## Feedforward Compensation

In general, a properly designed feedforward/feedback control system will always improve performance over a simple feedback control system, independent of the process uncertainty, provided only  that the measured disturbance does not enter directly. (Source: [Feedforward Control](http://www.bgu.ac.il/chem_eng/pages/Courses/oren%20courses/Chapter_9.pdf)) Disturbance rejection and steady-state error.

## The Challenge

We challenge you to figure out what do to get the steady-state error to become virtually 0. First, set the integral gain to 0 so you aren't relying on that feedback. Then, use the information we've given you so far to edit the torque equation. If you would like some hints, check out these links.

* [Feedforward Compensation]()
* [The Motion of a Pendulum](https://phys.libretexts.org/Bookshelves/University_Physics/Book%3A_Introductory_Physics_-_Building_Models_to_Describe_Our_World_(Martin%2C_Neary%2C_Rinaldo%2C_and_Woodman)/13%3A_Simple_Harmonic_Motion/13.04%3A_The_Motion_of_a_Pendulum)

## Solution: Gravity Compensation 

The gravity terms, so in this case the gravitational force pulling the pendulum towards its natural equilibrium position, tend to cause static positioning errors, so some robot manufacturers include a gravity model in the control law. The complete control law takes the form: torque = PID + gravity model.
