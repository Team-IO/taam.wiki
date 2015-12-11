# ![Conveyors](images/banner_conveyors.png) 

Presenting, Taam Industries Multi-Purpose Transport Belts ® - also known as conveyors! The heartbeat of your factory. Transport items in multiple lanes, process them on the fly and stash 'em away.

## ![Wooden Conveyor](images/productionline_conveyor1.png) Wooden Conveyor 
The wooden conveyors are for basic item transfer, rather slow and susceptible to water and humidity in general. They will jam up once in a while when they get wet or due to higher humidity during rainfall. A "light" hit with a wrench should clear that problem in most cases.

Wooden conveyors are compatible to conveyor-aware machines, but not to appliances.

DEVELOPER NOTE: Humidity & Jamming up are not yet implemented. Status here: [#130](https://github.com/Team-IO/taam/issues/130)

## ![Conveyor](images/productionline_conveyor2.png) Conveyor 
A fair bit more advanced technology is available with the most recent edition of Taam Industries Multi-Purpose Transport Belts ®, based on waterproof metal and strong electrical motors.
Through much faster travel speed, reliable transport and a lot of automation appliances they enable possibilities of an intgrated production line beyond anything ever seen.

Metal conveyors are compatible to conveyor-aware machines and conveyor appliances.

## ![Conveyor](images/productionline_conveyor3.png) High Throughput Conveyor 
Not fast enough? Meh. Greedy guts. Aaaaahm, sorry for the interruption.  
Even faster travel comes at a cost. More pricey for sure, high throughput conveyors only use their center lane for forwards transport and cannot be used with appliances.

High throughput conveyors compatible to conveyor-aware machines, but not to appliances.

## Usage

Each machine in the conveyor system has 9 slots. On machines, these slots can be blocked (e.g. if they are obstructed). Conveyors move the items in these slots forward, as far as possible, until they hit something else or are transferred to the next conveyor/a conveyor aware machine. The direction can be changed by using a wrench on the coneyor.

When items reach the end of a conveyor and there is no further machine or conveyor to transfer to, they will drop onto the ground. Item entities sitting on top of a conveyor (and some select conveyor aware machines) will be transferred to the corresponding slot as long as the item stack fits in there. Existing item stacks will be combined as far as possible.

On conveyors, most slots are available to other machines/pipes/hoppers/etc respective to their side. The middle slot is available on the top and bottom sides, the edges on their respective side, corners are not available.

Stacks can be taken from the conveyors by right-clicking with an empty hand, and put onto the conveyor with an item in hand. This will choose the nearest slot.

**Dev Note:** Keep in mind that aiming at the slots can be difficult when they partially moved their content. Slot aiming is always absolute to the conveyor block (divided into 9 sections in a 3x3 grid). This will be improved at some point, see issue [#157](https://github.com/Team-IO/taam/issues/157) for progress.

## Appliances
See [[Conveyor Appliances]]