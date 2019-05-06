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

The `IPython.core.debugger` supports the standard interactive python debugger [commands](https://appletree.or.kr/quick_reference_cards/Python/Python%20Debugger%20Cheatsheet.pdf)
(breakpoints etc.). Place `set_trace()` in the executed code and the simulator drops to shell. 

![cs](https://github.com/simulator0/SIML/blob/master/imgs/pdb_cs.png)

Set the `VERBOSE` flag and the JPN prints resource internals depending on the level.

```Python
VERBOSE = 0 # control verbose level of simulation_load/store/init/run()
#     0:= silent
#     1:= stringify each resource each step
#     2:= 1 with repr() instead of str()
```

# License

    MIT License

    Copyright (c) 2019 jr

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.