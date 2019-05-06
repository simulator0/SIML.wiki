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


# Exchanges

The ccxt library currently supports the following 135 cryptocurrency exchange markets and trading APIs:
