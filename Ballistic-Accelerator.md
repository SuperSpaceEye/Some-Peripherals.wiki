### Ballistic Accelerator is a block that provides various ballistic functions in a peripheral.
Peripheral name - "ballistic_accelerator"

Basically all of the functions are from [there](https://gist.github.com/SuperSpaceEye/c33443213605d1bf35f81737c9058dc2), but executed on JVM and exposed in a peripheral

#### timeInAir(y_projectile_in_air, y_target_pos, projectile_y_velocity, gravity, drag, max_steps)
* y_projectile_pos - starting position of projectile
* y_target_pos - position of a target
* projectile_y_velocity - initial vertical velocity of a projectile. Should be blocks/tick
* gravity (D 0.05) - subs from the velocity this number every tick
* drag (D 0.99) - multiplies velocity by this number every tick
* max_steps (D 1000000) - maximum amount of steps function can simulate projectile

#### tryPitch(pitch_to_try, initial_speed, length, distance, cannon, target, gravity, drag, max_steps)
* pitch_to_try - in degrees
* initial_speed - total initial speed of a projectile
* length - length of the cannon barrel
* distance - horizontal distance between target and cannon as sqrt(Dx\*Dx + Dz\*Dz)
* cannon - position of a cannon. Should be a table like `{x, y, z}`
* target - position of a target. Should be a table like `{x, y, z}`
* gravity (D 0.05) - subs from the velocity this number every tick
* drag (D 0.99) - multiplies velocity by this number every tick
* max_steps (D 1000000) - maximum amount of steps function can simulate projectile

#### calculatePitch(cannon, target, initial_speed, length, amin, amax, gravity, drag, max_delta_t_error, max_steps, num_iterations, num_elements, check_impossible)
* cannon - position of a cannon. Should be a table like `{x, y, z}`
* target - position of a target. Should be a table like `{x, y, z}`
* initial_speed - blocks/t
* length - length of the cannon barrel
* amin (D -30) - minimal pitch that the function will try
* amax (D 60) - maximum pitch that the function will try
* gravity (D 0.05) - subs from the velocity this number every tick
* drag (D 0.99) - multiplies velocity by this number every tick
* max_delta_t_error (D 1) - max_delta_t_error = maximum difference between horizontal and vertical times to target before declaring target impossible to hit. Only matters if check_impossible is enabled
* max_steps (D 1000000) - maximum amount of steps function can simulate projectile
* num_iterations (D 5) - number of refining iterations
* num_elements (D 20) - number of pitches function will try per refining iteration
* check_impossible (D true) - does additional check for targets that are impossible to hit

#### batchCalculatePitches(cannon, targets, initial_speed, length, amin, amax, gravity, drag, max_delta_t_error, max_steps, num_iterations, num_elements, check_impossible)
Has the same arguments as calculatePitch, but instead of singular target, it will calculate several targets in one fn call. targets should be a list of positions, like `{{x1, y1, z1}, {x2, y2, z2}, ...}`
