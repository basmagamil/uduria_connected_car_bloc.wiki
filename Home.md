# Welcome to the uduria_connected_car_bloc wiki!

## About the App

This Flutter mobile application acts as a speedometer that measures the speed of a moving vehicle. It also offers two features: measuring the time the vehicle takes to go from 10 km/h to 30 km/h, and from 30 km/h to 10 km/h.

## App Components

**1. Speedometer:**

The speed of the device was measured using the geolocator flutter plugin. It provides specific access to the device location. I’ve used the speed that can be found in the current position object that I got from this plugin.

**2. Measuring the time the vehicle takes to go from a specific speed (10 km/h) to another (30 km/h) and vice versa:**

I've used a stopwatch that resets and starts counting when the vehicle passes 10 and stops when it reaches 30 and another that does the opposite. I listen to the position stream of the geolocator plugin, and based on it I start/stop the stopwatch. I use a timer periodic function to update my duration state each second.

There is a tolerance window that should be adjusted according to the device accuracy, this window is the window in which the stopwatch will be stopped/started. I have set the tolerance to be 0 in my application, which means the stopwatch will start/stop when it hits exactly 10 or 30. This variable can be easily changed.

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