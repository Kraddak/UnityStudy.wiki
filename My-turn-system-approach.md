All turn-based games have this concept in common, unrelated actions/commands simply cannot happen when an animation/event is running in a turn. If you have confirmed an action, you can't at the same time issue another action, you will have to wait for the character to finish what is doing. Of course this concept is much deeper than this, many things can actually happen during a turn (let's just think about the overwatch mechanic of XCOM enemy unknown), but the concept is actually simple, we want a way to issue commands only one by one, and if one command is running, then the user will simply have to wait.
To us this means that we want a system that monitors player input, records command, and blocks other actions (for example another user command) until the current one is finished.

## A consideration about the MonoBehaviour.Update() function
Who is familiar with Unity, know that when we want to make any kind of action during a period of time, then writing code in Update is a possibility. Therefore if we want to have a system that monitors the player input, we would need to check here for user command and the rest. While studying the strategy game course by CodeMonkey a similar notion to the below is proposed.

[Update example](https://github.com/Kraddak/UnityStudy/blob/a594b345b610b4a6f6c935a3ba0bca4f8950e653/TurnSystem/UnitActionSystem.cs#L38)
```C#
    private void Update(){ 
        // if this boolean is true, then no command is registered right? The update function will terminate here
        if(isBusy) return;

        // of course there will be a enemy turn, and the player can't interact while the enemy is moving
        if(!TurnSystem.Instance.IsPlayerTurn())
            return;

        // a way of asking Unity if the cursor is over a game object and not the "void"
        if(EventSystem.current.IsPointerOverGameObject())
            return;

        // we may have some conditions to check before issuing the user's command
        if(TryHandleUnitSelection()) return;

        // we finally execute the action
        HandleSelectedAction();
    }
```
This is a good starting point, we funnel every user input through this code, and if we don't mess things up, everything would go right. I have nothing against this approach, it is simple and effective, but I am not really satisfied by this for the following reasons.
This approach requires a few consideration. Main of all that the "boolean isBusy" is touched every time really carefully. Every action needs to put it to true when starts, and false when it ends. And the course propose a really good way to do it by the usage of events.
We can see that every time the HandleSelectedAction() is called we indeed [set the isBusy to true](https://github.com/Kraddak/UnityStudy/blob/a594b345b610b4a6f6c935a3ba0bca4f8950e653/TurnSystem/UnitActionSystem.cs#L69)

 