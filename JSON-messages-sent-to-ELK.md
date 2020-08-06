Please find here all JSON structures that are sent to ELK

-- Not up-to-date / To be updated

### Static JSON generation
	# Define Agent JSON
    "agent":{
    "version":"[ELKMonitoringVersion]",
    "type":"metricbeat",
    "ephemeral_id":"[EphemeralID]",
    "hostname":"[LPARName]",
    "id":"[AgentID]"
    }

    # Define Host JSON
    "host":{
    "frame":"[LPARHost]",
    "site":"[HostingSite]",
    "app":"[LPARAppName]",
    "name":"[LPARName]",
    "hostname":"[LPARName]",
    "architecture":"[LPARArch]",
    "id":"[LPARRndID]",
    "containerized":false,
    "os":{
    "platform":"AIX",
    "version":"[AIXVersion]",
    "family":"AIX",
    "name":"AIX",
    "kernel":"[AIXVersion]",
    "codename":"AIX"
    }}

    # Define ECS JSON
    "ecs":{
    "version":"[ECSVersion]"
    }
	
	
	# This JSON message is generated at daemon start and reused for every JSON messages generated	
	ELKMonitoringVersion	This var refers to compatible ELK version. Currently, the script is developped for ELK 7.5.0 version
	ECSVersion		This var refers to compatible ELK version. Currently, the script is developped for ECS 1.1.0 version
	AgentID			This var contains the unique node ID that persists across daemon restarts
	EphemeralID		This var contains the ephemeral node ID that is generated at each daemon restarts
	LPARRndID		This var contains the unique node ID that persists across daemon restarts
	AIXVersion		This var contains AIX current version of the LPARs
	LPARName		This var contains LPAR hostname value
	LPARArch		This var contains AIX current Power hardware architecture (P7/P8/P9) of the LPARs
	
	# Added custom informations
	LPARHost (host.frame)		This var contains serial of the hosting frame
	HostingSite (host.site)		This var can be configured to contain DC identity
	LPARAppName (host.app)		This var can be configured to contain LPAR application name



### Dynamic JSON generation
	
	# Define Service Type
	JSONServiceType = (
    "service":{
    "type":"[ServiceType]"
    },)
	
	# Define Event Dataset
    JSONEventDataset = (
    "event":{
    "module":"[ServiceType]",
    "duration":[ComparisonTimer],
    "dataset":"[EventDataset]"
    },)

	# Define Metricset
    JSONMetricSet = (
    "metricset":{
    "name":"[MetricSet]",
    "period":1
    })


    # All those values are generated at each JSON message
	MetricSet		This var contains the metricset name currently generated
	ServiceType		This var contains the type of the metricset currently generated
	ComparisonTimer		This var contains the time in sec since last execution of the current metricset
	EventDataset		This var contains the date/time of measurement of the current metricset
	


### Filebeat

	{
	"log":{
	"file":{
	"path":"[log.file.path]"
	},
	"offset": [log.offset] ,
	"pattern":"[log.pattern]"},

	"message":"[message]",
	"input":{
	"type":"log"
	},
	"service":{
	"type":"customfilebeat"
	},
	"event":{
	"timezone":"+00:00",
	"module":"customfilebeat",
	"dataset":"custom.[FilebeatConfigName]"
	}
	}
	
	
	# Tried to copy Filebeat behaviour into this daemon
	FilebeatConfigName	Derivered from Filebeat plugin's configuration file. 
				Ex: syslog.filebeat.conf will give "custom.syslog" as FilebeatConfigName
	service.type		Added "customfilebeat" service type
	event.dataset		custom.[FilebeatConfigName]
	log.file.path		Full path to the target file
	log.offset		Offset of the finding in the file
	log.pattern		Pattern found in the line's log
	message			Full line content
	
	

### system.custom

	"system":{"custom":{"ItemName":{"name":"system.custom.[ScriptName].name","value":"system.custom.[ScriptName].value"}}})

            
	system.custom		Added "custom" system metricset
	[ScriptName]		Derivered from Custom Metric plugin's configuration file. 
				Ex: uptime.custom.conf will give "uptime" as ScriptName
	metricset.name				customexec_[ScriptName]
	system.custom.[ScriptName].name		Return first column of the scrpit output (space separated)
	system.custom.[ScriptName].value	Return the rest of the line output
			


### system.PingPlotter

	"system":{"pingplotter":{
	"destination":""[system.pingplotter.destination]"",
	"packet_loss_rate":"[system.pingplotter.packet_loss_rate]",
	"rtt_avg":"[system.pingplotter.rtt_avg]",
	"rtt_max":"[system.pingplotter.rtt_max]",
	"packet_duplicate_rate":"[system.pingplotter.packet_duplicate_rate]"}}
			
	# Creating new metricset
	system.pingplotter				Added "pingplotter" system metricset
	metricset.name					pingplotter
	system.pingplotter.destination			Return the destination of the PING
	system.pingplotter.packet_loss_rate		Return the Packet loss rate
	system.pingplotter.rtt_avg			Return the RTT average
	system.pingplotter.rtt_max			Return the RTT max
	system.pingplotter.packet_duplicate_rate	Return the Packet duplicate rate



### system.core

    "system":{
    "core":{
    "softirq":{
    "pct":[CPUSoftIRQPCTNorm]},
    "steal":{
    "pct":[CPUStealPCTNorm]},
    "idle":{
    "pct":[CPUIdlePCTNorm]},
    "system":{
    "pct":[CPUSystemPCTNorm]},
    "irq":{
    "pct":[CPUIRQPCTNorm]},
    "nice":{
    "pct":[CPUNicePCTNorm]},
    "id":1,
    "user":{
    "pct":[CPUUserPCTNorm]},
    "iowait":{
    "pct":[CPUIOWaitPCTNorm]}}}
		
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only


### system.cpu

	"system":{"cpu":{"cores":[NumProcString],
    "custom":{"cpuphysusage":[CPUPhysc],
    "cpuentusagepct":[CPUEntcPCT],
    "onlinevcpu":[CurrOnlineVCPU],
    "cpuentalloc":[CpuEntAlloc],
    "vcpualloc":[VCPUAlloc],
    "cpuinterrupt":[CpuInterrupt],
    "contextswitch":[ContextSwitch],
    "involcontextswitch":[InvolContextSwitch],
    "volcontextswitch":[VolContextSwitch],
    "syscall":[SysCall],
    "LogicalContextSwitch":[LogicalContextSwitch],
    "cpurunqueue":[CPURunQueue],
    "cpublockqueue":[CPUBlockQueue],
    "cpurawioqueue":[CPURawIOQueue],
    "cpuwaitqueue":[CPUWaitQueue]},
    "steal":{"pct":[CPUStealPCTNorm]},
    "idle":{"pct":[CPUIdlePCTNorm]},
    "nice":{"pct":[CPUNicePCTNorm]},
    "softirq":{"pct":[CPUSoftIRQPCTNorm]},
    "system":{"pct":[CPUSystemPCTNorm]},
    "iowait":{"pct":[CPUIOWaitPCTNorm]},
    "total":{"pct":[CPUTotalNorm]},
    "user":{"pct":[CPUUserPCTNorm]},
    "irq":{"pct":[CPUIRQPCTNorm]}
    }}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	
	# New added metrics to existing metricset (system.cpu.custom.xxx)
	system.cpu.custom.cpuphysusage		Physical CPU usage
	system.cpu.custom.cpuentusagepct	Entitlement % used
	system.cpu.custom.onlinevcpu		Number of online VCPU	
	system.cpu.custom.cpuentalloc		CPU Entitlement
	system.cpu.custom.vcpualloc		VCPU allocation
	system.cpu.custom.cpuinterrupt		CPU interrupts
	system.cpu.custom.contextswitch		CPU context switches
	system.cpu.custom.involcontextswitch	CPU involontary conext switches
	system.cpu.custom.volcontextswitch	CPU volontary conext switches
	system.cpu.custom.syscall		Number of syscall
	system.cpu.custom.LogicalContextSwitch	Number of logical conext switches
	system.cpu.custom.cpurunqueue		CPU runqueue
	system.cpu.custom.cpublockqueue		CPU blockqueue
	system.cpu.custom.cpurawioqueue		CPU wioqueue
	system.cpu.custom.cpuwaitqueue		CPU waitqueue
   


### system.fc

	"system":{"fc":{"name":"[FcCard]",
	"in":{"packets":[CurrFcCardReadPackets],
	"errors":[CurrFcCardReadErrors],
	"dropped":[CurrFcCardReadDropped],
	"bytes":[CurrFcCardReadBytes]},
	"out":{"errors": + CurrFcCardWriteErrors],
	"dropped":[CurrFcCardWriteDropped],
	"packets":[ CurrFcCardWritePackets],
	"bytes":[CurrFcCardWriteBytes]}}}
			
	# As Fiber Channel metricset does not exists on metrixbeat,
	# I created the same than network but for FC adapters
	system.fc.xxxx 
	
	

### system.network

	"system":{"network":{"name":"[NetworkCard]",
	"in":{"packets":[CurrNetCardReadPackets],
	"errors":[CurrNetCardReadErrors],
	"dropped":[CurrNetCardReadDropped],
	"bytes":[CurrNetCardReadBytes]},
	"out":{"errors":[CurrNetCardWriteErrors],
	"dropped":[CurrNetCardWriteDropped],
	"packets":[CurrNetCardWritePackets],
	"bytes":[CurrNetCardWriteBytes]}}}
			
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	


### system.load

    JSONToSendValues = (
    "system":{"load":{"1":[LoadOne],
    "5":[LoadFive],
    "15":[LoadFifteen],
    "norm":{"1":[LoadOnePerCore],
    "5":[LoadFivePerCore],
    "15":[LoadFifteenPerCore]},
    "cores":[NumProcString]}})
	
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	


### system.memory

	# Custom metrics
    "custom":{"virtualmemory":{"value":[VirtualMemUsed],"pct":[VirtualMemUsedPCT]},"cachedmemory":{"value":[CacheMemUsed],"pct":[CacheMemUsedPCT]},
    "pagefaultpersec":[pagefault],"ram":{"pageinpersec":[rampagein],"pageoutpersec":[rampageout]},
    "swap":{"pageinpersec":[swappagein],"pageoutpersec":[swappageout]},"reclaimspersec":[reclaims],"pagescannedpersec":[pagescanned],
    "pagesfreedpersec":[pagesfreed],"pendingiowaitpersec":[pendingiowait],"pagenumberpersec":[pagenumber],"lruablepagespersec":[lruablepages],
    "freepagespersec":[freepages],"pinnedpagespersec":[pinnedpages],"numpermpct":[numpermpct],"filepagespersec":[filepages],
    "numclientpct":[numclientpct],"clientpagespersec":[clientpages],"blockedio":{"diskpersec":[diskblockedio],"swappersec":[swapblockedio],
    "fspersec":[fsblockedio],"clientfspersec":[clientfsblockedio],"externalpagerfspersec":[externalpagerfsblockedio]},"computpagespct":[computpagespct]}

    # Classical metrics
    "system":{
    "memory":{
	"custom":{"virtualmemory":{"value":[VirtualMemUsed],"pct":[VirtualMemUsedPCT]},"cachedmemory":{"value":[CacheMemUsed],"pct":[CacheMemUsedPCT]},
    "pagefaultpersec":[pagefault],"ram":{"pageinpersec":[rampagein],"pageoutpersec":[rampageout]},
    "swap":{"pageinpersec":[swappagein],"pageoutpersec":[swappageout]},"reclaimspersec":[reclaims],"pagescannedpersec":[pagescanned],
    "pagesfreedpersec":[pagesfreed],"pendingiowaitpersec":[pendingiowait],"pagenumberpersec":[pagenumber],"lruablepagespersec":[lruablepages],
    "freepagespersec":[freepages],"pinnedpagespersec":[pinnedpages],"numpermpct":[numpermpct],"filepagespersec":[filepages],
    "numclientpct":[numclientpct],"clientpagespersec":[clientpages],"blockedio":{"diskpersec":[diskblockedio],"swappersec":[swapblockedio],
    "fspersec":[fsblockedio],"clientfspersec":[clientfsblockedio],"externalpagerfspersec":[externalpagerfsblockedio]},"computpagespct":[computpagespct]},)	
    "total":[RealMemTotal],
    "used":{
    "bytes":[RealMemUsed],
    "pct":]RealMemUsedPCT]},
    "free":]RealMemFree],
    "actual":{
    "free":[RealMemFree],
    "used":{
    "pct":[RealMemUsedPCT],
    "bytes":[RealMemUsed]}},
    "swap":{
    "in":{
    "pages":[swappagein]},
    "out":{
    "pages":[swappageout]},
    "readahead":{
    "pages":[readaheadpages],
    "cached":[readaheadcached]},
    "total":[TotalSwapBytes],
    "used":{
    "bytes":[UsedSwapBytes],
    "pct":[UsedSwapPCT]},
    "free":[FreeSwapBytes]},
    "hugepages":{
    "total":[hugepagestotal],
    "used":{
    "pct":[hugepagespct],
    "bytes":[hugepagesbytes]},
    "free":[hugepagesfree],
    "reserved":[hugepagesreserved],
    "surplus":[hugepagessurplus],
    "default_size":[hugepagesdefaultsize],
    "swap":{
    "out":{
    "fallback":[pagefault],
    "pages":[swappageout]}}}}})
	
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	
	# New added metrics to existing metricset (system.memory.custom.xxx)
	system.memory.custom.virtualmemory.value		Virtual memory used
	system.memory.custom.virtualmemory.pct			Virtual memory used (%)
	system.memory.custom.cachedmemory.value			Cached memory used
	system.memory.custom.cachedmemory.pct			Cached memory used (%)
	system.memory.custom.ram.pageinpersec			Page in  RAM per second
	system.memory.custom.ram.pageoutpersec			Page out RAM per second
	system.memory.custom.swap.pageinpersec			Page in SWAP per second
	system.memory.custom.swap.pageoutpersec			Page out SWAP per second
	system.memory.custom.pagefaultpersec			Page fault per second
	system.memory.custom.reclaimspersec			Page reclaim per second
	system.memory.custom.pagescannedpersec			Page scanned per second
	system.memory.custom.pagesfreedpersec			Page freed per second
	system.memory.custom.pendingiowaitpersec		Memory pending IO per second
	system.memory.custom.pagenumberpersec			Page count handled per second
	system.memory.custom.lruablepagespersec			LRUable pages per second
	system.memory.custom.freepagespersec			Free pages per second
	system.memory.custom.pinnedpagespersec			Pinned pages per second
	system.memory.custom.numpermpct				Page used for file (%)
	system.memory.custom.filepagespersec			Page used for file per sec
	system.memory.custom.numclientpct			Client pages (%)
	system.memory.custom.clientpagespersec			Client page fault per second
	system.memory.custom.computpagespct			Computational pages (%)
	system.memory.custom.blockedio.diskpersec		Memory blocked IO at disk level
	system.memory.custom.blockedio.swappersec		Memory blocked IO at swap level
	system.memory.custom.blockedio.fspersec			Memory blocked IO at FS level
	system.memory.custom.blockedio.clientfspersec		Memory blocked IO at ClientFS level	
	system.memory.custom.blockedio.externalpagerfspersec	Memory blocked IO at External pager FS level
	
	

### system.process.summary

    "system":{"process":{"summary":{"zombie":[ZombiePS],
    "active":[ActivePS],
    "unknown":[UnknownPS],
    "dead":[DeadPS],
    "total":[TotalProcessesCount],
    "sleeping":[SleepingPS],
    "running":[RunningPS],
    "idle":[IdlePS],
    "stopped":[StoppedPS]}}}
	
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	# Only difference, I converted AIX defunct processes into zombie...
	
### system.socket.summary

    "system":{
    "socket":{
    "summary":{
    "all":{
    "count":[TotalConnections],
    "listening":[CountLISTEN]},
    "tcp":{
    "memory":0,
    "all":{
    "listening":[CountLISTEN],
    "established":[CountESTABLISHED],
    "close_wait":[CountCLOSE_WAIT],
    "time_wait":[CountTIMED_WAIT],
    "fin_wait1":[CountFIN_WAIT_1],
    "fin_wait2":[CountFIN_WAIT_2],
    "closed":[CountCLOSED],
    "syn_send":[CountSYNSEND],
    "last_ack":[CountLAST_ACK],
    "syn_received":[CountSYNRECEIVED],
    "orphan":0,
    "count":[CountTCP]}},
    "udp":{
    "all":{
    "count":[CountUDP]},
    "memory":0}}
	
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only	



### system.diskio

	"system":{"diskio":{"iostat":{
	"await":[Globalawait],
	"service_time":[IoServiceTime],
	"busy":[IoBusy],
	"read":{"per_sec":{
	"bytes":[DiskReadBytes]},
	"await":[DiskReadAwait],
	"request":{
	"merges_per_sec":[DiskReadRequestMergePerSec],
	"per_sec":[DiskReadCount]}},
	"write":{
	"request":{
	"merges_per_sec":[DiskWriteRequestMergePerSec],
	"per_sec":[DiskWriteCount]},
	"per_sec":{
	"bytes":[DiskWriteBytes]},
	"await":[DiskWriteAwait]
	},"queue":{
	"avg_size":[IoQueueAVGSize]},
	"request":{
	"avg_size":[IORequestAVGSize]}},
	"name":"[DiskName]",
	"read":{
	"bytes":[DiskReadBytes],
	"count":[DiskReadCount],
	"time":[DiskReadTime]},
	"write":{
	"bytes":[DiskWriteBytes],
	"count":[DiskWriteCount],
	"time":[DiskWriteTime]},
	"io":{"time":[IoAwait]}}}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
        


### system.filesystem

	"system": {"filesystem": {"type": "jfs",
	"total":[FSTotal],
	"mount_point": "[FSMountPoint]",
	"available":[FSAvailable],
	"files":[InodeUsed],
	"free_files":[InodeFree],
	"device_name": "[FSDeviceName]",
	"free":[FSAvailable],
	"used": {"pct":[FSUsedPCT],
	"bytes":[FSUsed]}}}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
            
			

### system.fsstat

    "system":{"fsstat":{"total_size":{"free":[FSTotalSizeFree],
    "used":[FSTotalSizeUsed],
    "total":[FSTotalSize]},
    "count":[FSTotalCount],
    "total_files":[FSTotalFiles]}}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	
	

### system.hpmstat

	{"cpugeneral":{"cycleperinst": + CyclePerInst + ,"instpercycle": + InstPerCycle + ,"l2missrate": + L2MissRate + ,"l3missrate": + L3MissRate + ,"itlbmissrate": + ITLBMissRate + },
    "smtmode":{"smt2": + Smt2Inst + ,"smt4": + Smt4Inst + ,"smt8": + Smt8Inst + },
    "cpucachereload":{"l2cachemiss": + L2cachemiss + ,"local": + LocalCacheReload + ,"remote": + RemoteCacheReload + ,"distant": + DistantCacheReload + },
    "cpuaffinity":{"S0rd": + S0rd + ,"S1rd": + S1rd + ,"S2rd": + S2rd + ,"S3rd": + S3rd + ,"S4rd": + S4rd + ,"S5rd": + S5rd + ,"S3hrd": + S3hrd + ,"S4hrd": + S4hrd + ,"S5hrd": + S5hrd + }}
	
	
	# Creating new metricset
	system.hpmstat		Added "hpmstat" system metricset
	metricset.name		hpmstat
	
	## Adding 4 HPM sub categories into hpmstat metricset
	# CPU General
	system.hpmstat.cpugeneral.cycleperinst		Return the number CPU cycles per instruction
	system.hpmstat.cpugeneral.instpercycle		Return the number CPU instructions per cycle
	system.hpmstat.cpugeneral.l2missrate		Return the CPU L2 cache miss rate
	system.hpmstat.cpugeneral.l3missrate		Return the CPU L3 cache miss rate
	system.hpmstat.cpugeneral.itlbmissrate		Return the CPU ITLB miss rate
	
	# SMT Modes
	system.hpmstat.smtmode.smt2		Return the number CPU cycles per instruction
	system.hpmstat.smtmode.smt4		Return the number CPU instructions per cycle
	system.hpmstat.smtmode.smt8		Return the CPU L2 cache miss rate
	
	# CPU Cache reload, one of my favorite for modern hypervisor monitoring
	system.hpmstat.cpucachereload.l2cachemiss	Return the number CPU cycles per instruction
	system.hpmstat.cpucachereload.local		Return the number CPU cache reaload done locally
	system.hpmstat.cpucachereload.remote		Return the number CPU cache reaload done remotly
	system.hpmstat.cpucachereload.distant		Return the number CPU cache reaload done distantly
	
	# CPU Affinity
	system.hpmstat.cpuaffinity.S0rd		S0rd memory accesses
	system.hpmstat.cpuaffinity.S1rd		S1rd memory accesses
	system.hpmstat.cpuaffinity.S2rd		S2rd memory accesses
	system.hpmstat.cpuaffinity.S3rd		S3rd memory accesses
	system.hpmstat.cpuaffinity.S4rd		S4rd memory accesses
	system.hpmstat.cpuaffinity.S5rd		S5rd memory accesses
	system.hpmstat.cpuaffinity.S3hrd		S3hrd memory accesses
	system.hpmstat.cpuaffinity.S4hrd		S4hrd memory accesses
	system.hpmstat.cpuaffinity.S5hrd		S5hrd memory accesses

	
	

### system.hypervisor

	All HypervisorTopics :		"cede confer prod read enter remove bulk_remove get_ppp set_ppp clear_ref eoi ipi cppr migrate_dma send_logical_lan add_logicl_lan_buf xirr PURR others page_init"
	For each HypervisorTopics :	{"nbcall":[HypervisorTopicsNbcall],"lpartimepct":[HypervisorTopicsLpartimePCT],"phyptimepct":[HypervisorTopicsHypervisortimePCT],"avgcalltime":[HypervisorTopicsAVGCalltime],"maxcalltime":[HypervisorTopicsMAXCalltime]}

	# Creating new metricset
	system.hypervisor		Added "hypervisor" system metricset
	metricset.name		hypervisor
	
	# Return 4 values for each following hypervisor topics:
	# cede confer prod read enter remove bulk_remove get_ppp set_ppp clear_ref eoi ipi cppr migrate_dma send_logical_lan add_logicl_lan_buf xirr PURR others page_init
	system.hypervisor.[HypervisorTopics].nbcall			Return the number of call
	system.hypervisor.[HypervisorTopics].lpartimepct		Return the LPAR time (%)
	system.hypervisor.[HypervisorTopics].phyptimepct		Return the hypervisor time (%) of call
	system.hypervisor.[HypervisorTopics].avgcalltime		Return the average call time
	system.hypervisor.[HypervisorTopics].maxcalltime		Return the max call time



### system.process

	"system": {
	"process": {
	"memory": {
	"rss": {
	"pct":[ProcessMemoryRssPCT],
	"bytes":[ProcessMemoryRssBytes]},
	"share":[ProcessMemoryShare],
	"size":[ProcessMemorySize]},
	"cmdline": "[ProcessCmdline]",
	"cpu": {
	"total": {
	"value":[ProcessCpuTotalValue],
	"pct":[ProcessCpuTotalPCT],
	"norm": {
	"pct":[ProcessCpuTotalPCTNorm]}},
	"start_time": "[ProcessCpuStartTime]"},
	"fd": {
	"open":[ProcessFdOpen],
	"limit": {
	"soft":[ProcessFdOpenlimitSoft],
	"hard":[ProcessFdOpenlimitHard]}},
	"state": "[ProcessState]"}},
	"process": {
	"args":[FinalCmdString],
	"name": "[ProcessExecutable]",
	"pid":[ProcessPid],
	"ppid":[ProcessPpid],
	"pgid":[ProcessPgid],
	"working_directory": "[ProcessCwd]",
	"executable": "[ProcessName]"},
	"user": {
	"name": "[ProcessUsername]"}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only
	# For now, this function is using too much CPU to be used very frequently or at all... Need some rework...
           


### system.socket

	"network":{
	"type":"[ConnectionIPVersion]",
	"iana_number":"[ConnectionIPVersionId]",
	"direction":"unknown"
	},
	"user":{
	"id":"[ConnectionProcessuserId]",
	"name":"[ConnectionProcessuser]",
	"full_name":"[ConnectionProcessuser]"
	},
	"process":{
	"pid":[ConnectionProcessPID],
	"executable":"[ConnectionProcess]",
	"name":"[ConnectionProcess]",
	"args":[FinalCmdString]
	},
	"system":{
	"socket":{
	"local":{
	"ip":"[LocalAddr]",
	"port":[LocalPort]
	},
	"process":{
	"cmdline":"[ConnectionProcess]"
	},
	"remote":{
	"ip":"[RemoteAddr]",
	"port":[RemotePort]
	}
	}
	},
	"destination":{
	"ip":"[RemoteAddr]",
	"port":[RemotePort]
	},
	"source":{
	"ip":"[LocalAddr]",
	"port":[LocalPort]
	}
	
	# Same metrics than metricbeat. Corresponding vars in daemon script for information only

