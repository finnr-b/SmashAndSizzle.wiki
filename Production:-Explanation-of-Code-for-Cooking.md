# The Flow Script:

This script stores the value of the burger order, sets the default plate value to 0, and initialises a timer for the order to be made within the time limit. If the food is not made within the time, the player is sent to a game-over screen. If it is made in time, the player is sent to a victory screen instead.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;
    using TMPro;

    public class GameFlow : MonoBehaviour
    {
    public static int orderValue = 1450;
    public static int plateValue = 0000;
    public static float orderTimer = 30;
    public TextMeshProUGUI timerText;

    // Start is called before the first frame update
    void Start()
    {
        orderTimer = 30;
    }

    // Update is called once per frame
    void Update()
    {
        orderTimer -= Time.deltaTime;

        if (orderTimer <=0)
        {
            SceneManager.LoadScene("GameOverScreen");
        }

        timerText.text = "Time: " + Mathf.CeilToInt(orderTimer).ToString();
    }
    }


# Serving the plate.

As mentioned earlier, this is the script that serves the customer's meal.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class ServePlate : MonoBehaviour
    {
        // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnMouseDown()
    {
        if (GameFlow.orderValue == GameFlow.plateValue)
        {
            Debug.Log("You served the correct order YIPPIE!!!");
            SceneManager.LoadScene("EndScreen");
        }
    }
}

# Putting the food on the plate

This script makes sure that the food that's clicked on will spawn on the plate. The only food not included in this script is the patty, whicb has it's own script.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ClickPlace : MonoBehaviour
{
    public Transform cloneObject;
    public int foodValue;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    public void OnMouseDown()
    {
        if (gameObject.name == "topbun")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Cheese_low.")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Cheese_low.001")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Lettuce_low.001")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Lettuce_low.002")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Tomato_low")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Tomato_low.001")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "Tomato_low.002")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        if (gameObject.name == "bottombun_low")
            Instantiate(cloneObject, new Vector3(0.682f, 1.16049f, 2.12f), cloneObject.rotation);

        GameFlow.plateValue += foodValue;
        Debug.Log(GameFlow.plateValue + " " + GameFlow.orderValue);
    }
}

# The Patty Script

This script makes sure the patty spawns on the grill when selected. There is a second script that makes sure it cooks.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PattyController : MonoBehaviour
{
    public Transform cloneObject;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnMouseDown()
    {
        if (gameObject.name == "Patty_low.001")
            Instantiate(cloneObject, new Vector3(-0.927f, 1.1565f, 1.808f), cloneObject.rotation);
    }
}

# Cooking the Patty

This script makes sure the patty cooks as mentioned before.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CookMove : MonoBehaviour
{

    private int foodValue=0;
    private MeshRenderer pattyMaterial;
    private string stillcooking = "yes";

    // Start is called before the first frame update
    void Start()
    {
        pattyMaterial = GetComponent<MeshRenderer>();
        StartCoroutine(cookTimer());
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnMouseDown()
    {
        GetComponent<Transform>().position = new Vector3(-0.893f, 1.1565f, 2.0716f);
        GameFlow.plateValue += foodValue;
        stillcooking = "no";
    }

    IEnumerator cookTimer()
    {
        yield return new WaitForSeconds(10);
        foodValue = 1000;
        if (stillcooking != "yes")
        pattyMaterial.material.color = new Color(.3f, .3f, .3f);
    }
}