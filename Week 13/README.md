# Week 13
Computer as a Medium
Repo for Computer as a Medium Fall 2026
Group name: Not up to code
Group memebers: Reese Willis, Yazmin Martinez, and Klaudia Lacayo
Reese Willis: task 3, Klaudia Lacayo: task 2, Yazmin Martinez: task 1
Task 1 and 3 Youtube video: https://youtu.be/-yRQRqWE6-s 
Task 2 Youtube video: https://www.youtube.com/watch?v=ywpwEqDqUg0 
Reese Willis:
using TMPro;
using UnityEngine;
using System.Collections;
public class Dialogue : MonoBehaviour
{
    public TextMeshProUGUI dialogueText;
    public string[] dialogues =
    {
"Hello, Santa!",
"We are behind on presents because Krampus is attacking us!",
"Please help us"
};

void Start()
    {
    }
    void Update()
    {
    }
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            StartCoroutine(ShowDialogue());
        }
    }
    IEnumerator ShowDialogue()
    {
        for (int i = 0; i < dialogues.Length; i++)
        {
            dialogueText.text = dialogues[i];
            yield return new WaitForSeconds(3f);
        }
        dialogueText.text = "";
    }
}

Yazmin Martinez
using UnityEngine;
using System.Collections;

public class SpawnEnemy : MonoBehaviour
{
    public GameObject enemyPrefab;

    public float spawnRangeX;
    public float spawnRangeY;

    public bool isSpawning = true;

    void Start()
    {
        StartCoroutine(SpawnEnemyNow());
    }

    void Update()
    {

    }

    IEnumerator SpawnEnemyNow()
    {
        while (isSpawning == true)
        {
            Spawn();

            yield return new WaitForSeconds(3f);
        }
    }

    void Spawn()
    {
        float randomX = Random.Range(-spawnRangeX, spawnRangeX);
        float randomY = Random.Range(-spawnRangeY, spawnRangeY);

        Vector3 spawnPosition = transform.position +
            new Vector3(randomX, randomY, 0f);

        Destroy(
            Instantiate(enemyPrefab, spawnPosition, Quaternion.identity),
            5f
        );
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            isSpawning = false;
        }
    }
}

Klaudia Lacayo:
using UnityEngine;

public class HotCocoaSpawner : MonoBehaviour
{
    public GameObject hotCocoaHealthPackPrefab;
    public Transform[] spawnPoints;

    private void Start()
    {
        if (hotCocoaHealthPackPrefab == null)
        {
            Debug.LogWarning("Drag the hot cocoa prefab into the spawner.", this);
            return;
        }

        if (spawnPoints == null || spawnPoints.Length == 0)
        {
            Debug.LogWarning("Add the three hot cocoa spawn points.", this);
            return;
        }

        int index = Random.Range(0, spawnPoints.Length);
        Transform spawnPoint = spawnPoints[index];

        if (spawnPoint == null)
        {
            Debug.LogWarning("One of the hot cocoa spawn point slots is empty.", this);
            return;
        }

        Instantiate(hotCocoaHealthPackPrefab, spawnPoint.position, Quaternion.identity);
    }
}