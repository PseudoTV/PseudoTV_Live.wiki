All Global Settings apply to all channels as their default, Use Advanced Channel Rules to apply rules to individual channels.

# General

# AutoTune

# Options

# Globals

## Parser

* Interleave set value - Applies to all channels built using multiple paths. Each path is parsed individually. Interleave content from each path before finalizing the channel. Below is a demonstration of the process.

    `# In         [[1,2,3,4,5],['a','b','c','d'],['A','B','C','D','E']]`
    `# Out sets=0 [1, 2, 3, 4, 5, 'a', 'b', 'c', 'd', 'A', 'B', 'C', 'D', 'E'] `
    `# Out sets=1 [1, 'a', 'A', 2, 'b', 'B', 3, 'c', 'C', 4, 'd', 'D', 5, 'E'] `
    `# Out sets=4 [1, 2, 3, 4, 'a', 'b', 'c', 'd', 'A', 'B', 'C', 'D', 5, 'E'] `

# Fillers

# Multi-Room

# Miscellaneous

