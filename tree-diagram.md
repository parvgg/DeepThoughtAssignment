# Tree Diagram — The Daily Reflection Tree

```mermaid
flowchart TD
    START([START\nGood evening...]) --> A1_OPEN

    A1_OPEN{{"A1_OPEN\nHow would you describe today?"}}
    A1_OPEN -->|Productive / Mixed| A1_Q1_HIGH
    A1_OPEN -->|Challenging / Frustrating| A1_Q1_LOW

    A1_Q1_HIGH{{"A1_Q1_HIGH\nWhat made it happen?"}}
    A1_Q1_HIGH -->|Prepared / Adapted| A1_Q2_INT
    A1_Q1_HIGH -->|Team / Lucky| A1_Q2_EXT

    A1_Q1_LOW{{"A1_Q1_LOW\nWhat was your first instinct?"}}
    A1_Q1_LOW -->|Control / Push through| A1_Q2_INT
    A1_Q1_LOW -->|Wait / Feel stuck| A1_Q2_EXT

    A1_Q2_INT{{"A1_Q2_INT\nHow much of today did you shape?"}}
    A1_Q2_INT -->|Most / Some| A1_R_INT
    A1_Q2_INT -->|A little / Barely| A1_R_EXT

    A1_Q2_EXT{{"A1_Q2_EXT\nWas there a choice you missed?"}}
    A1_Q2_EXT -->|Yes / Maybe| A1_R_INT
    A1_Q2_EXT -->|Not really / Too close| A1_R_EXT

    A1_R_INT[/"A1_R_INT ✦ Reflection\nYou see your hand in today..."/]
    A1_R_EXT[/"A1_R_EXT ✦ Reflection\nTough days pull attention outward..."/]

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT --> BRIDGE_1_2

    BRIDGE_1_2(["— Now let's shift from how you handled things\n— to what you gave. —"])
    BRIDGE_1_2 --> A2_OPEN

    A2_OPEN{{"A2_OPEN\nThink about one interaction today..."}}
    A2_OPEN -->|Helped / Did extra| A2_Q1_CONT
    A2_OPEN -->|Not noticed / Frustrated| A2_Q1_ENT

    A2_Q1_CONT{{"A2_Q1_CONT\nWhat was driving the help?"}}
    A2_Q1_CONT --> A2_Q2

    A2_Q1_ENT{{"A2_Q1_ENT\nHow long did the frustration stay?"}}
    A2_Q1_ENT --> A2_Q2

    A2_Q2{{"A2_Q2\nWhat does work owe you right now?"}}
    A2_Q2 -->|Fairly treated / Meaningful work| A2_R_CONT
    A2_Q2 -->|Recognition / Growth| A2_R_ENT

    A2_R_CONT[/"A2_R_CONT ✦ Reflection\nYou spent today thinking about what you could give..."/]
    A2_R_ENT[/"A2_R_ENT ✦ Reflection\nNoticing when effort isn't recognized is valid..."/]

    A2_R_CONT --> BRIDGE_2_3
    A2_R_ENT --> BRIDGE_2_3

    BRIDGE_2_3(["— Now let's widen the lens —\n— who else was in your day? —"])
    BRIDGE_2_3 --> A3_OPEN

    A3_OPEN{{"A3_OPEN\nWho comes to mind for today's\nbiggest challenge?"}}
    A3_OPEN -->|Just me| A3_Q1_SELF
    A3_OPEN -->|Team / Colleague / Customer| A3_Q1_WIDE

    A3_Q1_SELF{{"A3_Q1_SELF\nDid you notice anyone else today?"}}
    A3_Q1_SELF -->|Noticed + acted| A3_R_WIDE
    A3_Q1_SELF -->|Noticed / Didn't / Unsure| A3_R_SELF

    A3_Q1_WIDE{{"A3_Q1_WIDE\nDid that awareness change how you acted?"}}
    A3_Q1_WIDE -->|Yes / Somewhat / Not sure| A3_R_WIDE
    A3_Q1_WIDE -->|Not really| A3_R_SELF

    A3_R_SELF[/"A3_R_SELF ✦ Reflection\nThe days that feel most meaningful\nhave someone else in them..."/]
    A3_R_WIDE[/"A3_R_WIDE ✦ Reflection\nYou kept others in view. That's perspective."/]

    A3_R_SELF --> SUMMARY
    A3_R_WIDE --> SUMMARY

    SUMMARY[["SUMMARY\nLocus: {axis1.dominant}\nOrientation: {axis2.dominant}\nRadius: {axis3.dominant}\n{summary_reflection}"]]
    SUMMARY --> END

    END([END\nSee you tomorrow.])

    %% Styling
    classDef startEnd fill:#1a1a1e,stroke:#c8a96e,color:#c8a96e,rx:20
    classDef question fill:#18181c,stroke:#2a2a30,color:#e8e4dc
    classDef reflection fill:#18181c,stroke:#c8a96e,color:#c8a96e,font-style:italic
    classDef bridge fill:#0e0e10,stroke:#2a2a30,color:#7a7570,font-style:italic
    classDef summary fill:#18181c,stroke:#7ab3c8,color:#7ab3c8

    class START,END startEnd
    class A1_OPEN,A1_Q1_HIGH,A1_Q1_LOW,A1_Q2_INT,A1_Q2_EXT question
    class A2_OPEN,A2_Q1_CONT,A2_Q1_ENT,A2_Q2 question
    class A3_OPEN,A3_Q1_SELF,A3_Q1_WIDE question
    class A1_R_INT,A1_R_EXT,A2_R_CONT,A2_R_ENT,A3_R_SELF,A3_R_WIDE reflection
    class BRIDGE_1_2,BRIDGE_2_3 bridge
    class SUMMARY summary
```

## Legend

| Shape | Type | Meaning |
|---|---|---|
| Rounded rectangle `([...])` | start / end | Session boundary |
| Diamond `{{...}}` | question | Employee picks an option |
| Parallelogram `/[...]/` | reflection | Employee reads an insight |
| Stadium `([...])` | bridge | Auto-advancing transition |
| Double rectangle `[[...]]` | summary | Final synthesis |

Decision nodes are not shown separately in this diagram — their routing logic is represented by labeled edges on the question nodes above.
```
