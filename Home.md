Welcome to the go-cache wiki!

## Go-cache
### describe the chosen project, what does the system do, where did you find it, why did you select it
go-cache is an in-memory key:value store/cache similar to memcached that is suitable for applications running on a single machine. Its major advantage is that, being essentially a thread-safe map[string]interface{} with expiration times, it doesn't need to serialize or transmit its contents over the network.

## Memcached
Memcached is a high performance multithreaded event-based key/value cache store intended to be used in a distributed system.

## Migrating go-cache to CI
describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.

## CI workflows
Explain the CI workflows you have set up.

## CI Change Scenario
describe a sample scenario with screen shots that shows the CI workflows at work

## Team work log
describe a log book of all work that team members performed on this project, including times and tasks performed.

## References
1. https://github.com/patrickmn/go-cache
2. https://github.com/memcached/memcached
