# Community Waste Collection & Recycling Reporting System — Flowchart

```mermaid
Flowchart TD
    Start([Start])  Menu[/Display Welcome Menu:<br/>1. Report Waste<br/>2. Schedule Recycling Pickup<br/>3. Exit/]
    Menu  InputChoice[/Input User Choice/]
    
    InputChoice  Check1{Choice = 1?<br/>Report Waste}
    Check1 – Yes  InputWaste[/Input location, waste type,<br/>and description/]
    InputWaste  ValidWaste{Are details<br/>complete?}
    ValidWaste – No  ErrWaste[/Display: Missing details,<br/>please try again/]  InputWaste
    ValidWaste – Yes  SaveWaste[Save report &<br/>generate Report ID]
    SaveWaste  ConfirmWaste[/Display: Report submitted!/]
    ConfirmWaste  Another{Submit another<br/>request?}

    Check1 – No  Check2{Choice = 2?<br/>Schedule Pickup}
    Check2 – Yes  InputPickup[/Input address, recyclable type,<br/>and preferred date/]
    InputPickup  CheckSlot[Check collection<br/>availability]
    CheckSlot  SlotAvail{Slot<br/>available?}
    SlotAvail – No  ErrSlot[/Display: Date unavailable,<br/>choose another/]  InputPickup
    SlotAvail – Yes  SavePickup[Confirm pickup schedule<br/>& save]
    SavePickup  ConfirmPickup[/Display: Pickup confirmed!/]
    ConfirmPickup  Another

    Check2 – No  Check3{Choice = 3?<br/>Exit}
    Check3 – Yes  Bye[/Display: Thank you for keeping<br/>the community clean/]
    Check3 – No  Invalid[/Display: Invalid option/]  Menu

    Another – Yes  Menu
    Another – No  Bye
    Bye  End([End])
```


