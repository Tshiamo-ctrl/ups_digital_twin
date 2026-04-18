# UPS Control System (Digital Twin)

This is a system that manages a collection or fleet of UPS (uninterrupted power supply) systems, interactively and in real time to avoid those pesky interruptions from poor supply management.

The entire fleet of UPS systems can be viewed, edited, and managed from a centralised control panel page where you can click into any of the UPS units in the fleet and find and manage everything from voltage to inverter temp.

The system used explicit cleanup and lazy startup such that the stream spins up only when a client actually connects to the server.

## Machine Learning Layer

The system is powered by two systems running simultainiously

### .1 The Isolation Forest model:  
is used for failure prediction by checking for the current status of things like voltage stability, thermal stress health proxy etc.

### .2 The Simulation Engine model:  
Is a more speculative looking at load spikes and batter degradation to provide insight on "what happens if..."

## Strategic management Layer 

This sits above the simulation layer consolidating data into simple single click type of actions that can manage the UPS fleet according to the users priorites like protecting the batteries, or saving the most money and the like.