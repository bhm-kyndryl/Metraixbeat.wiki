### Tried to make the same than "metricbeat" LINUX daemon 
        * Basically, can work with all JSON receiver :-)
	* Working without modifications to ELK stack
 	* Integration into ECS native dashboards is good. No need to make rework
 	* Possible to specify multiple Elastic servers for HA
	* Queueing messages in case of Elastic servers failure
	* Performance of the daemon is overall good without much impact on system but sample rate is lower than LINUX metricbeat... I'm not DEV and i'm alone :-)


### Fully based on Python3 
	Tested only with 3.7 and 3.8 but should work with other Python3 versions
	Only 2 dependencies to install from PIP before using it
		requests for handling easily and properly TCP requests
                "/opt/bin/python3 -m pip install requests"
		pingparsing to enable the "Ping Plotter" plugin
                "/opt/bin/python3 -m pip install 'pingparsing<1.0.0' "


### Few minutes for tuning Parameter.conf file and the daemon is ready to go
	See project wiki for all parameters that can be adjusted in "Parameters.conf" file
	
	
### Adding more metrics for AIX for fine monitoring ! (See project wiki  for full details)
	Added new metricset from "hpmstat"  command (smt mode usage, CPU cache reload and affinity, etc...)
	Added new metricset from "lparstat" command (monitoring hypervisor work on key metrics)
	Added tags for Host identification (frame serial, Datacenter, Application)
	Added metrics for hypervisor, memory and CPU (A lot...)
	
	
### Developped new Dashboards and detailed views for AIX to reflect all metricsets (see project wiki )
	Need some rework and embellishment for sure... 
  
  
### Tried to add filebeat "basic" functionality inside this metraixbeat daemon
	Tailing a file and catch events depending of specified patterns
	Each Target File and matching patterns can be configured inside a simple JSON file (see project wiki )
	Target File sanity is checked in many way (by inode, size, name, etc ...)
	TODO Need to handle mutliline separator for huge log stack like JAVA. For now, working good with log file content ending with "\n"
  
  
### Added functionality to send the result of SH script directly into ELK
	Each executed script and sample rate can be configured inside a simple JSON file (see project wiki )
  
  
### Things that are not tunable for now and/or need rework
	Bug in buckets
		Visual builder is not taking into account "min_doc_count" value and the result is that we can see some gaps in graphs when zoom in is to high.
		I think this is mainly because my sample rates are lower than metrixbeat. 	Those empty bucket should be replace by previous non-empty bucket value but it is not... 
		I will create a ticket to ELK team for that.	
	ELK Version
		This development is based on ELK 7.5.0. It should work with other higher versions (until JSON messages are not modified for metricsets...)
		Didn't tested it on other version as I need time for that and i dont need it now.
	Index names
		You can configure a part of the metricbeat and filebeat index but naming convention hardly coded
		"ex: 'metricbeat' will create metricbeat-7.5.0-2020-01-30" (ELK 7.5.0 is this current Metraixbeat version)
	system.socket.summary
		This metricset requires a lot of CPU to be generated. I keep it schedule but with low sample rate because very usefull
	system.socket metricset can be generated but take a lot of CPU resources
		This metricset requires too much CPU to be generated. I disable it by scheduling it every month in "Parameters.conf" file... Need rework !
