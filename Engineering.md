# Level Select Hub

The Level select screen will be a level in wich the character moves to a set plate and can press a button to enter that level currently character movement is not implemented however the main function of the level hub is implemented as you can switch to another level by pressing spacebar when standing on the plate. This is shown in the GIF below:

![LevelHubGif](https://user-images.githubusercontent.com/58529814/70341356-aef28f80-184a-11ea-8342-e14a46cfb431.gif)

# Minigame 1: HollySNAKE

The first minigame is inspired by Snake and will feature the main character Hobson moving around a room collecting things while obstacles spawn that he must avoid. The prototype for this feature currently has the movement completed.

![Snake1 Gif](https://user-images.githubusercontent.com/58529814/70340202-3ab6ec80-1848-11ea-8655-daa917a2a275.gif)

The above image shows the game with the character moving however the items he will need to pickup as well as the items he will need to avoid have not been implemented yet.

# Minigame 2: He A Hero

The second minigame is a Guitar Hero inspired game that will be designed using fruit and a chopping board. Temporary fruit assets have been used to create a prototype that represents how the final prototype will function.

![Hero1 Gif](https://user-images.githubusercontent.com/58529814/70337456-11e02880-1843-11ea-89bf-43b1f8f20e4f.gif)

This GIF shows the game functioning and the following screenshot will represent the output currently given by the protoype. 

![Command Log Gif](https://user-images.githubusercontent.com/58529814/70338256-7ea7f280-1844-11ea-8df3-490d54e8292e.gif)

The event happening in the above GIFs represent someone playing the game in its current state and the game returning feedback when they do the intended actions of the game ie, pressing the correct button when fruit is falling through.

This is currently bound to "D", "F", "J" and "K" as these are commonly used when touch typing due to having bumps on the F and the J key.

# Scripts Used

# Level Selection Script

public class Level1Select : MonoBehaviour
{
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space) && triggerStay)
        {
            SceneManager.LoadScene("MiniGame1"); ;
        }
    }

    bool triggerStay = false;

    void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.CompareTag("level1"))
        {
            triggerStay = true;
     
        }
    }

    void OnTriggerExit(Collider collision)
    {
        if (collision.gameObject.CompareTag("level1"))
        {
            triggerStay = false;
       
        }
    }

}

# Level Selection Script

[Level1Select.txt](https://github.com/JackWsmith/Assisted-Living-group-game/files/3933279/Level1Select.txt)


[Derek Wallis]