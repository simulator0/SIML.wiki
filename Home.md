# Overview

TODO genral
about
notation
sign convention
time model				
	
functions
	type	function	about
	generate test data	
		sample_recs	generate rectangular pattern/profile
		sample_sinus	generate waveform pattern/profile
	query	
		get_rss	access helper to return resource objects
		get_power	access helper to aggregate resource power
		get_power_grp	aggregates the power of a peer/collection
	parameter	
		get_param	calculates parameters foo
		get_params
	time rollbacks	
		jump_back	rollback time/logs to previous state
	general	
		simulation_init	generates data model and init. resources
		simulation_run	starts the simulation
	store and load	
		simulation_load	load simulation results into resource model
		simulation_store	store simulation results
	plot	
		plot_cords	plots resources by geo. coordinates
		plot_logs	plots one log per given resource
		plot_bar	plots multiple data series (pyplot wrap)
	conversion helpers
		to_kWh
		to_Ws	
		arc_to_deg
		deg_to_arc
		latlon_to_xyz
		xyz_to_latlon
		gen_coords
		center_point
(dictionary	
	mrss	ordered dict. storing resource objects
	mdata,mmap	data cuboid >foo and internal lookup map
	magg	stores arbitrary sets of resources)

Resource model
	building a custom resource
	resources
		TimeSeries
		Control
		Battery
		Inverter
		
examples
	one household load and pv
	one household load,pv,es and self charges
	two households load,pv and one battery
	

	

The structure of the framework can be outlined as follows:

```
                                 User
    +-------------------------------------------------------------+
    |                            CCXT                             |
    +------------------------------+------------------------------+
    |            Public            |           Private            |
    +=============================================================+
    │                              .                              |
    │                    The Unified CCXT API                     |
    │                              .                              |
    |       loadMarkets            .           fetchBalance       |
    |       fetchMarkets           .            createOrder       |
    |       fetchCurrencies        .            cancelOrder       |
    |       fetchTicker            .             fetchOrder       |
    |       fetchTickers           .            fetchOrders       |
    |       fetchOrderBook         .        fetchOpenOrders       |
    |       fetchOHLCV             .      fetchClosedOrders       |
    |       fetchTrades            .          fetchMyTrades       |
    |                              .                deposit       |
    |                              .               withdraw       |
    │                              .                              |
    +=============================================================+
    │                              .                              |
    |                     Custom Exchange API                     |
    |         (Derived Classes And Their Implicit Methods)        |
    │                              .                              |
    |       publicGet...           .          privateGet...       |
    |       publicPost...          .         privatePost...       |
    |                              .          privatePut...       |
    |                              .       privateDelete...       |
    |                              .                   sign       |
    │                              .                              |
    +=============================================================+
    │                              .                              |
    |                      Base Exchange Class                    |
    │                              .                              |
    +=============================================================+
```


# Debug

The `IPython.core.debugger` supports the standard interactive python debugger commands, e.g. breakpoints import set_trace#for ipdb

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")


![alt text](https://github.com/nblock/pdb-cheatsheet/releases/download/v1.2/pdb-cheatsheet.png "cheatsheet")


VERBOSE = 0
# control verbose level of simulation_load/store/init/run()
#     0:= silent
#     1:= stringify each resource each step
#     2:= 1 with repr() instead of str()


The ccxt library currently supports the following 135 cryptocurrency exchange markets and trading APIs:

# License