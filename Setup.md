### Step 1: Create your Statistics Data
1. Right-click in the **Content Browser** -> **Miscellaneous** -> **Data Asset**.
2. Select `GameplayStatsData` as the base class.
3. Open the newly created asset and add rows to the `Stats` array.
4. Assign a unique `GameplayTag` to each row (e.g., `Stats.Health`, `Stats.Mana`) and set their initial limits and values.  
*(Note: Rows are automatically renamed inline based on the selected tag for clean organization).*

<img width="617" height="129" alt="image" src="https://github.com/user-attachments/assets/7ddd2864-d680-402e-a60d-9a0a276ece2e" /> 
<img width="381" height="365" alt="image" src="https://github.com/user-attachments/assets/a007739b-f8f0-4f6d-ada0-6b5f5e13ed6a" />

### Step 2: Attach and Configure the Component
1. Open your character/pawn or actor Blueprint.
2. Click **Add Component** and search for `GameplayStats`.
3. Select the component, look at the **Details Panel**, and locate the `GameplayStats` category.
4. Assign the Data Asset you created in Step 1 to the **Stats Data** slot.
5. Leave **Auto Initialize** checked if you want the stats to load automatically on `BeginPlay`.

<img width="480" height="166" alt="image" src="https://github.com/user-attachments/assets/21ccffcb-7faf-4efb-8504-142a03c64ce2" />

### Step 3: Binding to Events (UI & Gameplay Logic)
The component provides two dynamic multicast dispatchers.  
You can bind to them in your Blueprints or C++ managers to update health bars, trigger damage popups, or play death animations:
* **OnStatInitialized:** Broadcasts once for each statistic when the system boots up.
* **OnStatChanged:** Broadcasts in real-time whenever a statistic's value, minimum limit, or maximum limit is modified.

<img width="368" height="303" alt="image" src="https://github.com/user-attachments/assets/768c11ea-7ec4-4384-a34d-804ea12c5856" />
