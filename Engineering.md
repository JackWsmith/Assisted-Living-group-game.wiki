# Level Select Hub

The Level select screen will be a level in wich the character moves to a set plate and can press a button to enter that level currently character movement is not implemented however the main function of the level hub is implemented as you can switch to another level by pressing spacebar when standing on the plate. This is shown in the GIF below:

![LevelHubGif](https://user-images.githubusercontent.com/58529814/70341356-aef28f80-184a-11ea-8342-e14a46cfb431.gif)

[Derek Wallis]
# Minigame 1: HollySNAKE

The first minigame is inspired by Snake and will feature the main character Hobson moving around a room collecting things while obstacles spawn that he must avoid. The prototype for this feature currently has the movement completed.

![Snake1 Gif](https://user-images.githubusercontent.com/58529814/70340202-3ab6ec80-1848-11ea-8655-daa917a2a275.gif)

The above image shows the game with the character moving however the items he will need to pickup as well as the items he will need to avoid have not been implemented yet.

[Derek Wallis]
# Minigame 2: He A Hero

The second minigame is a Guitar Hero inspired game that will be designed using fruit and a chopping board. Temporary fruit assets have been used to create a prototype that represents how the final prototype will function.

![Hero1 Gif](https://user-images.githubusercontent.com/58529814/70337456-11e02880-1843-11ea-89bf-43b1f8f20e4f.gif)

This GIF shows the game functioning and the following screenshot will represent the output currently given by the protoype. 

![Command Log Gif](https://user-images.githubusercontent.com/58529814/70338256-7ea7f280-1844-11ea-8df3-490d54e8292e.gif)

The event happening in the above GIFs represent someone playing the game in its current state and the game returning feedback when they do the intended actions of the game ie, pressing the correct button when fruit is falling through.

This is currently bound to "D", "F", "J" and "K" as these are commonly used when touch typing due to having bumps on the F and the J key.

[Derek Wallis]
# Scripts Used

# Level Selection Script

```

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

```

# HollySNAKE Movement Script
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Movement : MonoBehaviour
{
    public float autoMove;
    private Vector2Int mapPosition;
    public float autoMoveLimit;
    private Vector2Int moveDirection;

    void Moving()
    {
        mapPosition = new Vector2Int(10, 10);
        autoMoveLimit = 0.5f;
        autoMove = autoMoveLimit;
        moveDirection = new Vector2Int(1, 0);
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.UpArrow)) {
            moveDirection.y = +1;
            moveDirection.x = 0;
        }

        if (Input.GetKeyDown(KeyCode.DownArrow))
        {
            moveDirection.y = -1;
            moveDirection.x = 0;
        }

        if (Input.GetKeyDown(KeyCode.LeftArrow))
        {
            moveDirection.y = 0;
            moveDirection.x = -1;
        }

        if (Input.GetKeyDown(KeyCode.RightArrow))
        {
            moveDirection.y = 0;
            moveDirection.x = +1;
        }

        autoMove += Time.deltaTime;
        if (autoMove >= autoMoveLimit)
        {
            mapPosition += moveDirection;
            autoMove -= autoMoveLimit;
        }


        transform.position = new Vector3(mapPosition.x, mapPosition.y);
        transform.eulerAngles = new Vector3(0, 0, GetAngleFromVector(moveDirection) - 90);

    }

        private float GetAngleFromVector(Vector2Int facing)
    {
        float n = Mathf.Atan2(facing.y, facing.x) * Mathf.Rad2Deg;
        if (n < 0) n += 360;
        return n;

    }

}

```
# He A Hero Hitting Block Script
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BlockColliderScript : MonoBehaviour
{
    void Update()
    {
if (Input.GetKeyDown(KeyCode.D) && triggerStay)
        {
            print("You Hit the Orange Block");
        }
    }

    bool triggerStay = false;

    void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.CompareTag("block"))
        {
            triggerStay = true;
            print("Orange Block can be Hit");
        }
    }

    void OnTriggerExit (Collider collision)
    {
if (collision.gameObject.CompareTag("block"))
        {
            triggerStay = false;
            print("Block Missed");
        }
    }

}

=========================================================

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BlockColliderScript1 : MonoBehaviour
{
    void Update()
    {
if (Input.GetKeyDown(KeyCode.F) && triggerStay)
        {
            print("You Hit the Pink Block");
        }
    }

    bool triggerStay = false;

    void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.CompareTag("block1"))
        {
            triggerStay = true;
            print("Pink Block can be Hit");
        }
    }

    void OnTriggerExit (Collider collision)
    {
if (collision.gameObject.CompareTag("block1"))
        {
            triggerStay = false;
            print("Pink Block Missed");
        }
    }

}

=========================================================

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BlockColliderScript2 : MonoBehaviour
{
    void Update()
    {
if (Input.GetKeyDown(KeyCode.J) && triggerStay)
        {
            print("You Hit the Green Block");
        }
    }

    bool triggerStay = false;

    void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.CompareTag("block2"))
        {
            triggerStay = true;
            print("Green Block can be Hit");
        }
    }

    void OnTriggerExit (Collider collision)
    {
if (collision.gameObject.CompareTag("block2"))
        {
            triggerStay = false;
            print("Green Block Missed");
        }
    }

}


=========================================================

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BlockColliderScript3 : MonoBehaviour
{
    void Update()
    {
if (Input.GetKeyDown(KeyCode.K) && triggerStay)
        {
            print("You Hit the Yellow Block");
        }
    }

    bool triggerStay = false;

    void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.CompareTag("block3"))
        {
            triggerStay = true;
            print("Yellow Block can be Hit");
        }
    }

    void OnTriggerExit (Collider collision)
    {
if (collision.gameObject.CompareTag("block3"))
        {
            triggerStay = false;
            print("Yellow Block Missed");
        }
    }

}


```

# He A Hero Score Script

```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ScoreCounter : MonoBehaviour
{

    int counter = 0;

    void Update()
    {
        
        bool triggerStay = false;

        if (Input.GetKeyDown(KeyCode.D) && triggerStay)
            {
                counter++;
                print(counter);
            }

        if (Input.GetKeyDown(KeyCode.F) && triggerStay)
        {
            counter++;
            print(counter);
        }

        if (Input.GetKeyDown(KeyCode.J) && triggerStay)
        {
            counter++;
            print(counter);
        }

        if (Input.GetKeyDown(KeyCode.K) && triggerStay)
        {
            counter++;
            print(counter);
        }


        void OnTriggerEnter(Collider collision)
        {
            if (collision.gameObject.CompareTag("catch"))
            {
                triggerStay = true;
            }
        }

        void OnTriggerExit(Collider collision)
        {
            if (collision.gameObject.CompareTag("catch"))
            {
                triggerStay = false;
            }
        }



  void OnGUI()
    {
        GUI.Label(new Rect(100, 100, 200, 50), "COUNTER: " + counter);
        {
        }
    }


    }
}

```


[Derek Wallis]