All Global Settings apply to all channels as their default, Use Advanced Channel Rules to apply rules to individual channels.

# General

# AutoTune

# Options

# Globals

## Parser

* **Interleave set value** - Interleave content from each path before finalizing the channel. Applies to multiple paths configurations where each path is parsed individually. Below is a demonstration of the process. FYI not to be confused with Even show distribution. 

    `# In [[1,2,3,4,5],['a','b','c','d'],['A','B','C','D','E']]`

    `# Out sets=0 [1, 2, 3, 4, 5, 'a', 'b', 'c', 'd', 'A', 'B', 'C', 'D', 'E'] `

    `# Out sets=1 [1, 'a', 'A', 2, 'b', 'B', 3, 'c', 'C', 4, 'd', 'D', 5, 'E'] `

    `# Out sets=2 [1, 2, 'a', 'b', 'A', 'B', 3, 4, 'c', 'd', 'C', 'D', 5, 'E'] `

# Fillers

# Multi-Room

# Miscellaneous

