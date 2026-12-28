<div align="center">
  <img src="https://cdn.hackclub.com/01a2bafc-ca08-7b2f-b038-077e1aa76f82/2026-12-27-224443_hyprshot.png" width="50%" heigh="50%"></img>
  <h1>rts</h3>
  <p>A path planning app for autonomous robots.</p>
</div>
<br>

rts is a (very WIP) path planner written in python using pygame that implements cubic bezier curves to, eventually, create fully profiles paths for robots to follow

Currently it lowk sucks cuz it cant really do much... things can be saved to json, but not in a very ideal way for a robot to follow

right now all i really have done is creating beziers and using the curvature to color them based on what speed the robot would go.

I was planning to work more on it, but i decided to put more time into my other project, solar, which is a motion library that would actually be able to command a robot to follow a path like this

because theres no use to a path planner if you cant test the path lol
