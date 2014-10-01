A guide to creating your first room. This guide assumes that you understand how to fork a repository, commit changes, and submit pull requests. If you do not, refer to <https://help.github.com/> first. In this guide, you will create a basic room with no contents or links.

### Fork the Database Repository  
Find the database repository at <https://github.com/Reddit-Mud/RMUD-DB>. Create your own fork of this repository. You will submit your finished area for inclusion in the game by submitting a pull request to this repository.

### Setup your Area  
Create a folder inside your fork under static/ with the name of your area. Confining your area to this subdirectory will prevent name collisions with the existing database.

### Create a Room File  
Create a file in this directory called 'basic_room.cs' and open it with your text editor of choice.

### Write the Code  
Copy this code into the file.  

    public class basic_room: RMUD.Room
    {
        public override void Initialize()
        {
            Short = "Building Guide -- Hello World!";
        }
    }

Note: It is vitally important that the class defined within the file has the same name as the file. Otherwise, the server won't be able to find it.

### Commit and Submit  
Commit the file to your local repository and submit a pull request to have the new area reviewed for inclusion.

### See Also:  
[[Building Guide - Room Properties|room-properties]]  
[[Building Guide - Area Guidelines|area-guidelines]]  
[[Building Guide - Scenery|scenery]]  
[[Building Guide - Links|links]]  

