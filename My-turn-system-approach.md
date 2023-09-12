All turn-based games have this concept in common, unrelated actions/commands simply cannot happen when an animation/event is running in a turn. If you have confirmed an action, you can't at the same time issue another action, you will have to wait for the character to finish what is doing. Of course this concept is much deeper than this, many things can actually happen during a turn (let's just think about the overwatch mechanic of XCOM enemy unknown), but the concept is actually simple, we want a way to issue commands only one by one, and if one command is running, then the user will simply have to wait.
To us this means that we want a system that monitors player input, records command, and blocks other actions (for example another user command) until the current one is finished.

## A consideration about the MonoBehaviour.Update() function
Who is familiar with Unity, know that when we want to make any kind of action during a period of time, then writing code in Update is a possibility. Therefore if we want to have a system that monitors the player input, we would need to check here for user command and the rest.

[Update example](https://github.com/Kraddak/UnityStudy/blob/a594b345b610b4a6f6c935a3ba0bca4f8950e653/TurnSystem/UnitActionSystem.cs#L38)

```C#
    private void Update(){ 
        if(isBusy) return;


        if(!TurnSystem.Instance.IsPlayerTurn())
            return;


        if(EventSystem.current.IsPointerOverGameObject())
            return;


        if(TryHandleUnitSelection()) return;


        HandleSelectedAction();
    }
```
 