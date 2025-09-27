Project: music-organizer-v3. A project to collect audio files.
Authors: David J. Barnes and Michael Kölling

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling

It is discussed in chapter 4.

To start:

Create a MusicOrganizer object on the object bench.
Use its methods to add, remove, and play files. The listAllFiles
method prints a list of the collection.

Part 3 

21. Yes it works.

22. it works.
    arrayLis1.getFirst()
    "heyyyy"   (String)
    
23. Done

24. public void listWithIndex() {
        int position = 0;
        for(String filename : files) {
            System.out.println(position + ": " + filename);
            position++;
        }
      }
      
25. Done.

26. public void listMatching(String searchString){
        boolean found = false;
        for(String filename : files) {
            if(filename.contains(searchString)) {
                // A match.
                System.out.println(filename);
                found = true;
            }
        }   if(!found) {
            System.out.println("No matches found");
        }
    }
    
27. public void playSampleByArtist(String artist)
    {
        for (String filename : files) {
            // Play a 15-second sample of this track
            player.playSample(filename);
        }
        
28. for (Track track : trackList)