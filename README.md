using UnityEngine;
using TMPro;
using System.Collections;
using UnityEngine.UI;

public enum BattleState 
{
    START,PLAYERTURN,ENEMYTURN,WON,LOST,EXP_SCREEN
}

public class BattleManager : MonoBehaviour
{

public Unit playerUnit;
public GameObject[] enemyPrefabs;
public Sprite[] floorBackgrounds;

public Image backgroundRenderer;

private Unit enemyUnit;
private GameObject currentEnemyInstance;

public TextMeshProUGUI battleText;
public TextMeshProUGUI floorNumberText;

public Slider playerHPSlider;

public BattleState state;

[Header("---Dungeon Settings---")]
public int currentFloor = 1;
public Image fadeOverlay;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        state = BattleState.START;

        if(fadeOverlay !=null)
        {
            fadeOverlay.gameObject.SetActive(true);
            fadeOverlay.color = new Color(0,0,0,0);
        }

        SetupBattle();

    }

    void SetupBattle()
    {
        int enemyIndex = Mathf.Clamp(currentFloor - 1, 0, enemyPrefabs.Length -1);

        currentEnemyInstance = Instantiate(enemyPrefabs[enemyIndex]);
        enemyUnit = currentEnemyInstance.GetComponent<Unit>();

        if(backgroundRenderer !=null && floorBackgrounds.Length > 0)
        {
            int bgIndex = Mathf.Clamp(currentFloor - 1,0,floorBackgrounds.Length - 1);
            backgroundRenderer.sprite = floorBackgrounds[bgIndex];
        }

        battleText.text = $"{enemyUnit.unitName}が現れた！";
        if(floorNumberText != null)
        {
            floorNumberText.text = currentFloor.ToString("D2");
        }

        UpdateHPUI();

        playerUnit.isGuarding = false;
        enemyUnit.isGuarding = false;

        Invoke("PlayerTurn",2.0f);
    }

    void PlayerTurn()
    {
        state = BattleState.PLAYERTURN;

        playerUnit.isGuarding = false;

        if(playerUnit.blueBuffTurns > 0)
        {
            playerUnit.blueBuffTurns--;

            if(playerUnit.blueBuffTurns == 0)
            {
                battleText.text="ぼうぎょりょくアップがきれた！";
            }
            else
            {
                battleText.text = "どうする？　行動を選択してください。";
            }   
        }
        else
        {
            battleText.text =  "どうする？　行動を選択してください。";
        }

       
    }

    public void OnAttackButton()
    {
        if(state !=BattleState.PLAYERTURN) return;

        bool isCrit;

        bool isDead = enemyUnit.TakeDamage(playerUnit.attackPower,out isCrit);
        int displayDamage = playerUnit.attackPower;
        if(isCrit) displayDamage = displayDamage *2;

        if(isCrit)
        {
            battleText.text =$"クリティカル！{enemyUnit.unitName}に{displayDamage}のダメージ!";
        }
        else
        {
        battleText.text =$"{playerUnit.unitName}の攻撃！　{enemyUnit.unitName}に{playerUnit.attackPower}のダメージ!";
        }

        if(isDead)
        {
            state = BattleState.WON;
            Invoke("CheckExperience",2.0f);
        }
        else
        {
            if(isCrit)
            {
                Invoke("PlayerTurn",2.0f);
            }
            else
            {
            state = BattleState.ENEMYTURN;
            playerUnit.RechargeColors(10);
            Invoke("EnemyTurn",2.0f);
            }
        }
    }

    public void OnGuardButton()
    {
        if(state !=BattleState.PLAYERTURN) return;

        playerUnit.isGuarding = true;
        battleText.text =$"{playerUnit.unitName}は　まもり　を　かためた！";

        state = BattleState.ENEMYTURN;
        playerUnit.RechargeColors(10);
        Invoke("EnemyTurn",2.0f);
    }

    public void OnGreenHealButton()
    {
        if(state !=BattleState.PLAYERTURN) return;
        int cost = 15;
        int healAmount = 25;

        bool isSuccess = playerUnit.UseGreenHeal(cost,healAmount);

        if(isSuccess)
        {
            battleText.text = $"[みどりのインク]を{cost}つかう！HPが{healAmount}　かいふく！";

            UpdateHPUI();

            state = BattleState.ENEMYTURN;
            Invoke("EnemyTurn",2.0f);
        }
        else
        {
            battleText.text = $"みどりのインクが　たりません（のこり：{playerUnit.currentGreen} / 必要：{cost}）";
        }
    }

    public void OnBlueShieldButton()
    {
        if(state != BattleState.PLAYERTURN) return;

        int cost = 10;

        if(playerUnit.currentBlue >= cost)
        {
            playerUnit.currentBlue -= cost;

            playerUnit.blueBuffTurns = 3;

            battleText.text =$"[あおのインク]を{cost}つかう！{playerUnit.unitName}のぼうぎょりょくが　3ターンのあいだ　アップした！";

            state = BattleState.ENEMYTURN;
            Invoke("EnemyTurn",2.0f);
        }
        else
        {
            battleText.text = $"あおのインクが　たりません（のこり：{playerUnit.currentBlue} / 必要：{cost}）";
        }
    }

    public void OnRedAttackButton()
    {
        if(state !=BattleState.PLAYERTURN) return;

        int cost = 20;

        if(playerUnit.currentRed >= cost)
        {
            playerUnit.currentRed -= cost;
            
            int specialDamage = Mathf.RoundToInt(playerUnit.attackPower * 1.5f);

            bool isCrit;
            bool isDead = enemyUnit.TakeDamage(specialDamage, out isCrit);

            battleText.text = $"[あかのインク]を{cost}つかう！{enemyUnit.unitName}に{specialDamage}ダメージ！";

            if(isDead)
            {
                state = BattleState.WON;
                Invoke("CheckExperience",2.0f);
            }
            else
            {
                state = BattleState.ENEMYTURN;
                Invoke("EnemyTurn",2.0f);
            }
        }
        else
        {
            battleText.text =$"あかのインクが たりません（のこり：{playerUnit.currentRed} / 必要：{cost}）";
        }
    }

    void EnemyTurn()
    {
        enemyUnit.isGuarding = false;

        bool isCrit;

        bool isDead = playerUnit.TakeDamage(enemyUnit.attackPower,out isCrit);

        int displayDamage = enemyUnit.attackPower;
        if(isCrit)displayDamage = enemyUnit.attackPower * 2;
        if(playerUnit.isGuarding)
        {
            displayDamage = displayDamage / 2;
            if(displayDamage < 1) displayDamage =1;
        }

        if(playerUnit.blueBuffTurns > 0)
        {
            displayDamage = Mathf.RoundToInt(displayDamage * 0.6f);
        }

        if(displayDamage < 1) displayDamage = 1;

        if(isCrit)
       {
           battleText.text = $"クリティカル！{playerUnit.unitName}に{displayDamage}のダメージ！";
       }
       else
       { 
           battleText.text =$"{enemyUnit.unitName}の攻撃！{playerUnit.unitName}に{displayDamage}のダメージ！";
       }

       UpdateHPUI();
           
        if(isDead)
        {
            state = BattleState.LOST;
           Invoke("EndBattle",2.0f);
        }
        else
        {
            if(isCrit)
            {
                Invoke("EnemyTurn",2.0f);
            }
            else
            {
            Invoke("PlayerTurn",2.0f);
            }
        }
    }

    void CheckExperience()
    {
        state = BattleState.EXP_SCREEN;
        bool leveledUp = playerUnit.GainExp(enemyUnit.rewardExp);

        battleText.text=$"{playerUnit.unitName}は{enemyUnit.rewardExp}の　けいけんち　を　えた！";

        if(leveledUp)
        {
            Invoke("ShowLevelUp",2.0f);
        }
        else
        {
            Invoke("TransitionToNextFloor",2.0f);
        }
    }

    void ShowLevelUp()
    {
        battleText.text =$"{playerUnit.unitName}は　れべる{playerUnit.level}に　なった！";
        Invoke("TransitionToNextFloor",2.0f);
    }

    void TransitionToNextFloor()
    {
        if(currentFloor < enemyPrefabs.Length)
        {
            StartCoroutine(ClimbStairsCoroutine());
        }
        else
        {
            Invoke("EndBattle",1.0f);
        }

      
    }

    IEnumerator ClimbStairsCoroutine()
    {
        battleText.text = "うえのかいへつづくかいだんをのぼっている";

        float duration = 1.0f;
        float elapsed =0f;
        while(elapsed < duration)
        {
            elapsed +=Time.deltaTime;
            if(fadeOverlay != null)
            {
                fadeOverlay.color = new Color(0,0,0,elapsed / duration);
            }
            yield return null;
        }

        currentFloor++;
        if(currentEnemyInstance != null)
        {
            Destroy(currentEnemyInstance);
        }
        playerUnit.RechargeColors(20);

        state = BattleState.START;
        SetupBattle();

        yield return new WaitForSeconds(0.5f);

        elapsed = 0f;
        while(elapsed < duration)
        {
            elapsed += Time.deltaTime;
            if(fadeOverlay != null)
            {
                fadeOverlay.color = new Color(0,0,0,1f -(elapsed / duration));
            }
            yield return null;
        }
        
    }
    void EndBattle()
    {
        if(state == BattleState.WON ||state == BattleState.EXP_SCREEN)
        {
            battleText.text ="バトルの勝利した!";
        }
        else if(state == BattleState.LOST)
        {
            battleText.text ="負けてしまった!";
        }
    }

    void UpdateHPUI()
    {
        if(playerHPSlider != null && playerUnit != null)
        {
            playerHPSlider.maxValue = playerUnit.maxHP;
            playerHPSlider.value = playerUnit.currentHP;
        }
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
