### Development quality
	As I already told, i'm not DEV but i did my best as usual :-)
	A friend devops told me that the result was not so bad but i'm fully open to corrections/advises/etc..
### Performance impact
	All is a matter of timers !
	The overall daemon mechanism seems good, stable and not leaking.
	Each metricset require different amounts of CPU. So playing with timers (number of second between each sample) in Parameters.conf, it is possible to find you're own balance.
	By default, balancing is good for me, but maybe not for you :-)
### Only system.socket and system.socket.summary are affected by CPU issue
	Need some rework to be able to execute them at the necessary sample rate

