Smash and Sizzle features a functioning Main Menu, Pause Menu and Game Over Screen. This page will serve as an explanation for the scripts which I have written:

# The Menus: # 

## Main Menu: ## 

With this script, the player can do two things. The player can start and quit the game at any time. The player will see the main menu as soon as the game opens. Here's how the script looks:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class MainMenu : MonoBehaviour
    {
    // It's time to play the game.
    public void StartGame()
    {
        SceneManager.LoadScene("MainGame");
    }

    // Time to play something else.
    public void QuitGame()
    {
        Application.Quit();
        Debug.Log("The application has quit.");
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            Application.Quit();
            Debug.Log("The application has quit.");
        }
    }
    }

## Pause Menu: ## 

The pause menu I have created can be activated by pressing Esc on the keyboard. In the menu, the player can:

* Restart the level

* Go back to the Main Menu

* Quit the game

Here's how the script looks:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class PauseMenu : MonoBehaviour
    {
	public GameObject pauseMenu;
	public static bool isPaused;

	// Start is called before the first frame update
	void Start()
	{
		pauseMenu.SetActive(false);
		ammoCount.SetActive(true);
		playerHealth.SetActive(true);
	}

	// Update is called once per frame
	void Update()
	{
		if (Input.GetKeyDown(KeyCode.Escape))
		{
			if (isPaused)
			{
				ResumeGame();
			}
			else
			{
				PauseGame();
			}
		}
	}

	// Hold on a minute.
	public void PauseGame()
	{
		pauseMenu.SetActive(true);
		Time.timeScale = 0f;
		isPaused = true;
        Cursor.visible = true;
        Cursor.lockState = CursorLockMode.None;
    }

	// Ok, back to it.
	public void ResumeGame()
	{
		pauseMenu.SetActive(false);
		Time.timeScale = 1f;
		isPaused = false;
        Cursor.visible = false;
        Cursor.lockState = CursorLockMode.Locked;
    }

	// Let me try that differently
	public void RestartLevel()
    {
		Time.timeScale = 1f;
		SceneManager.LoadScene("MainGame");
    }
	// Ragequit
	public void GoToMainMenu()
	{
		Time.timeScale = 1f;
		SceneManager.LoadScene("MainMenu");
	}

	// Ragequit 2
	public void QuitGame()
	{
		Application.Quit();
		Debug.Log("The application has quit.");
	}
    }

## The End Script

This script enables the player to restart the game, return to the main menu, or quit the game entirely. This script is repeated on both the victory screen and the game-over screen.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class EndScreen : MonoBehaviour
{
    // Try again!
    public void RestartGame()
    {
        SceneManager.LoadScene("MainGame");
    }

    // Back to Menu
    public void GoToMainMenu()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene("MainMenu");
    }

    // Time to play something else.
    public void QuitGame()
    {
        Application.Quit();
        Debug.Log("The application has quit.");
    }
}