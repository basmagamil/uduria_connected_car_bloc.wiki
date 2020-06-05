# Welcome to the uduria_connected_car_bloc wiki!

## About the App

This Flutter mobile application acts as a speedometer that measures the speed of a moving vehicle. It also offers two features: measuring the time the vehicle takes to go from 10 km/h to 30 km/h, and from 30 km/h to 10 km/h.

## App Components

**1. Speedometer:**

The speed of the device was measured using the geolocator flutter plugin. It provides specific access to the device location. I’ve used the speed that can be found in the current position object that I got from this plugin.

**2. Measuring the time the vehicle takes to go from a specific speed (10 km/h) to another (30 km/h) and vice versa:**

I've used a stopwatch that resets and starts counting when the vehicle passes 10 and stops when it reaches 30 and another that does the opposite. I listen to the position stream of the geolocator plugin, and based on it I start/stop the stopwatch. I use a timer periodic function to update my duration state each second.

In order to specify whether the device is accelerating or decelerating, and to consequently decide on which stopwatch to start, I've used a flag that's true when the speed is less than 10 and is false when the speed is higher than 30. This flag implies that when the speed is less than 10, if it were to approach 10 again it must be accelerating then. And also that if the speed is higher than 30, then if it were to approach 30 again it must be decelerating. So my logic is to check this flag when the speed is between 10 and 30, if the flag is true then stopwatch1 should be counting, and if the flag is false then stopwatch2 should be counting.

## Testing

In order to be able to test my timer, I used a Stream<int> periodic function that returns a new value each second. It updates my speed with values that go from 40 to 0 and then back up again. I based my testing on this stream instead of the geolocator results so I can test it on my device at home.

## Implementation

I’ve implemented this task using two methods: [state & stateful widgets](https://github.com/basmagamil/uduria_connected_car) and BLoC with stateless widgets.

### 1. With states:
[Check here.](https://github.com/basmagamil/uduria_connected_car)

### 2. With BLoC:
**A. Event:**

CarEvent has two modes: 

- CarEventStarted: Once the application starts this is the event that is added, when this is the current event raised we start listening to the position stream from the geolocator plugin, and then raise the CarEventChanged.
- CarEventChanged: When this is the event raised we update our CarState.

**B. State:**

Our CarState consists of position, duration1 (from 10 km/h to 30 km/h) and duration2 (from 30 km/h to 10 km/h).