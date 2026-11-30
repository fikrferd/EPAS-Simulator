Login accounts
User name	Password	Role	What it can do
admin	Schneider123	administrator	Everything, including changing load shedding settings and feeder priorities
operator	Operator123	operator	Operate breakers and generators, acknowledge alarms, run simulations
viewer	Viewer123	viewer	View only. Control attempts are denied and logged
The user name and password are case-sensitive. After 3 wrong attempts the login locks for 30 s. Passwords are stored only as hashes in the file.
What is in the HMI
•	Layout: The screen follows your picture: a green "Electric Overview" header, a single-line diagram in the middle and an event list at the bottom. 
o	The header shows Project A, MV 13.8 kV, the logged-in user and role, date and time, and the Alarms, Tools and Exit buttons.
o	Green means energized, blue means de-energized, yellow means tripped, and orange means shed by load shedding.
•	Sources: There are 2 utility incomers (INC1 and INC2, each with a 15 MVA transformer) and 2 generators (G1 and G2, 5 MW each). Busbar A and Busbar B are linked by a bus tie.
•	Feeders: There are 8 outgoing feeders, F1–F4 on Bus A and F5–F8 on Bus B. Each has its own breaker and readings for kV, A, MW, Mvar and Hz.
•	Breaker control: Click any breaker, then Select and Execute. The HMI blocks unsafe operations, such as closing onto a dead utility, closing a generator that isn't running, or closing a tripped breaker before reset.
•	Generator control: Click a generator to start, stop, reset a trip, or switch between Auto and Manual.
•	Load shedding: Load shedding (FLS) is on Auto by default. When a utility or generator is lost, the loads that can be shed are shed one by one, lowest priority first, until the remaining sources can carry the load. 
o	P1 loads are never shed.
o	You can restore shed loads with the Restore Loads button.
o	If you set load shedding to OFF and trip a utility, the generators overload and trip, which shows a cascade blackout.
•	Tools drawer: This has scenarios for loss of Utility 1 or 2, loss of both, generator trips, total blackout, feeder fault injection, a plant load slider, and automation options.
•	Event list: The columns match your picture. Rows are red when active and unacknowledged, amber when acknowledged, green when returned to normal, and white for history. Click "Click to acknowledge" to acknowledge a row. You can filter the list and export it to CSV.
•	Views menu: This opens a load shedding priority table, trend charts for load and frequency, and a roles help page.
Both generators start in parallel with the utilities, so a utility loss immediately shows the shedding sequence. The ratings, loads and priorities are sample values. You can edit them near the top of the script.
The Schneider logo is only a text badge. Replace it with your official asset if you need the real logo.


