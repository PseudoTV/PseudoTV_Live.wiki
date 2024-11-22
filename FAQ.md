1. "... when an episode ends, the next episode/show on the channel starts 1-2 minutes into the episode."
   - Answer: Check your seek tolerance settings in PseudoTV Live, increase as needed...

1. "What is the sorting method for Globals, Channel Manager and SmartPlaylist so that the order is by episode..."
   - Answer: There are several factors to take into account. Let us start with the hierarchy of operations. Global and Advanced Rule sorting methods can only be overridden by a secondary sort method provided by a Dynamic SmartPlaylist or SmartPlaylist. The path structure of your channel needs to be taken into consideration. If you are using more than one path, each path is equally parsed order to build an array of content. Which will be interleaved with each other. *See Interleaving. 

             In short, there are many ways to accomplish episode ordering of various TV Shows, simplest being creating a "Episode" SmartPlaylist 
                       for each TV Show, select episode order. Then create a channel with multiple paths each mapped to the aforementioned 
                       SmartPlaylist. Then add an advanced channel rule to control interleaving to the amount of episodes from each playlist you'd like in blocks.