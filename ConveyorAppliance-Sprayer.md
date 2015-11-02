The sprayer allows items to be sprayed with fluids. It can hold up to four different flkuids, but one always has to be water. The water is required to clean the nozzles between switching of fluids.

The fluid to use can be set in the gui, or made dependent on the redstone signal strength. Possible modes available in the gui are fixed, round-robin (optional with block size), random and best-fit.

Round-robin with a block size will use the same fluid for x items, then switch. All modes will ignore an item if it cannot be sprayed with the current fluid. Round robin will count them regardless, switching fluid even if it was never used. Only best-fit will try and switch to a fluid where a recipe is available.

At the moment, only coloring of blocks with fluid dyes is possible.