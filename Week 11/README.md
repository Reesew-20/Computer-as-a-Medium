# Week 11
Computer as a Medium
Repo for Computer as a Medium Fall 2026
Group name: Not up to code
Group memebers: Reese Willis, Yazmin Martinez, and Klaudia Lacayo
Yazmin M. create the Mana, Reese W. Created the Health Pack and Klaudia L. created the trap
Mana Link: https://youtu.be/WrMG0LQHj5Q
Overall gameplay link: https://youtu.be/sOORhpts9is 

Klaudia code
using UnityEngine;

public class Trap : MonoBehaviour
{
    public PlayerHealth playerHealth;

    private void OnTriggerEnter2D(Collider2D other)
    {
        Debug.Log("Trap touched by: " + other.name);

        if (!other.CompareTag("Player"))
        {
            Debug.Log("This object does not have the Player tag.");
            return;
        }

        if (playerHealth == null)
        {
            Debug.LogError("Assign Player Health on the trap.");
            return;
        }

        playerHealth.health -= 10;
        Debug.Log("Health after trap: " + playerHealth.health);
    }
}

Reese Code
using UnityEngine;

public class HealthPack : MonoBehaviour
{
    private void OnTriggerEnter2D(Collider2D other)
    {
        PlayerHealth playerHealth = other.GetComponent<PlayerHealth>();

        if (playerHealth != null)
        {
            if (playerHealth.health < 100)
            {
                playerHealth.AddHealth(10);
            }

            Destroy(gameObject);
        }
    }
}
using UnityEngine;
using UnityEngine.InputSystem;

public class Playerattack : MonoBehaviour
{
    public Animator animator;

void Start()
    {

    }
    void Update()
    {
        Attack();
    }
    void Attack()
    {
        if (Keyboard.current.fKey.isPressed)
        {
            animator.SetBool("attack", true);
        }
        else
        {
            animator.SetBool("attack", false);
        }
    }
}
Yazmin code
using TMPro;
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMana: MonoBehaviour
{
    public int mana = 100;

    public TMP_Text manaText;

    public Animator animator;

    void Start()
    {
        UpdateManaText();
    }

    void Update()
    {
        if (Keyboard.current != null &&
            Keyboard.current.eKey.wasPressedThisFrame)
        {
            if (mana >= 10)
            {
                mana -= 10;

                UpdateManaText();

                animator.SetTrigger("vmagic moc");
            }
        }
    }

    void UpdateManaText()
    {
        if (manaText != null)
        {
            manaText.text = "Mana: " + mana;
        }
    }
}