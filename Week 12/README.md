# Week 12
Computer as a Medium
Repo for Computer as a Medium Fall 2026
Group name: Not up to code
Group memebers: Reese Willis, Yazmin Martinez, and Klaudia Lacayo
Reese Willis: task 1, Klaudia Lacayo: task 2, Yazmin Martinez: task 3
Speed boost / cookie and Movement: https://youtu.be/ydMG3Z48zzY 
Bullet: 
Reese Willis:
using UnityEngine;
using UnityEngine.InputSystem;
using System.Collections;
public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;

    private float speedX = 0f;
    private float speedY = 0f;

    public Rigidbody2D rb;
    public SpriteRenderer spriteRenderer;

    public Sprite santatop;
    public Sprite santadown;
    public Sprite santaleft;
    public Sprite santaright;
    public SpriteRenderer swordRenderer;
    public Transform sword;
    void Update()
    {
        Movement();
    }

    void FixedUpdate()
    {
        Vector2 movement = new Vector2(speedX, speedY);

        rb.MovePosition(
            rb.position + movement * Time.fixedDeltaTime
        );
    }

    void Movement()
    {
        if (Keyboard.current.aKey.isPressed)
        {
                speedX = -moveSpeed;
                spriteRenderer.sprite = santaleft;
                sword.localScale = new Vector3(.5f, -2, 1);
        }
        else if (Keyboard.current.dKey.isPressed)
        {
            speedX = moveSpeed;
            spriteRenderer.sprite = santaright;
            sword.localScale = new Vector3(.5f, 2, 1);
        }
        else
        {
            speedX = 0;
        }

        if (Keyboard.current.wKey.isPressed)
        {
            speedY = moveSpeed;
            spriteRenderer.sprite = santatop;
        }
        else if (Keyboard.current.sKey.isPressed)
        {
            speedY = -moveSpeed;
            spriteRenderer.sprite = santadown;
        }
        else
        {
            speedY = 0;
        }
    }
}
Klaudia Lacayo:
using UnityEngine;
public class Bullet : MonoBehaviour
{
    public int damage = 10;

    private void OnTriggerEnter2D(Collider2D other)
    {
        Enemy enemy = other.GetComponent<Enemy>();

        if (enemy == null)
        {
            return;
        }

        enemy.enemyHealth -= damage;

        Debug.Log("Enemy health after bullet: " + enemy.enemyHealth);

        Destroy(gameObject);
    }
}
Yazmin Martinez : 
using UnityEngine;
using System.Collections;

public class SpeedBoost : MonoBehaviour
{
    public float boostAmount = 1f;
    public float boostDuration = 1f;

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            PlayerMovement player = other.GetComponent<PlayerMovement>();

            if (player != null)
            {
                StartCoroutine(BoostSpeed(player));

                // Make the speed boost object disappear immediately
                Destroy(gameObject);
            }
        }
    }

    IEnumerator BoostSpeed(PlayerMovement player)
    {
        float originalSpeed = player.moveSpeed;

        player.moveSpeed += boostAmount;

        yield return new WaitForSeconds(boostDuration);

        player.moveSpeed = originalSpeed;
    }
}