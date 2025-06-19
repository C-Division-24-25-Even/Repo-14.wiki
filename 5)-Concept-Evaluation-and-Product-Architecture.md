## Task 1 - Assign weights to the objectives

| Objectives           | Weights |
|----------------------|---------|
| Safety               | 8       |
| Portability          | 6       |
| Durability           | 9       |
| Semi Automation      | 8       |
| Navigation           | 8       |
| Transport Efficiency | 9       |

---

## Task 2 - Write Pugh chart for the 4 alternative designs

| Design Objectives     | Weights | Design 1 - Robotic arm and transporter | Design 2 - Claw crane and Transporter | Design 3 - Scissor Lift and Conveyor Belt | Design 4 - Pallet transporter |
|-----------------------|---------|----------------------------------------|--------------------------------------|-------------------------------------------|-------------------------------|
| Safety                | 8       | ++                                     | DATUM                                | +                                         | +                             |
| Portability           | 6       | +                                      | DATUM                                | --                                        | +                             |
| Durability            | 9       | +                                      | DATUM                                | 0                                         | +                             |
| Semi Automation       | 8       | +                                      | DATUM                                | +                                         | -                             |
| Navigation            | 8       | 0                                      | DATUM                                | +                                         | -                             |
| Transport Efficiency  | 9       | +                                      | DATUM                                | ++                                        | --                            |
|                       |         |                                        |                                      |                                           |                               |
| **Score (+)**         |         | 31                                     | 0                                    | 42                                        | 15                            |
| **Score (-)**         |         | -17                                    | 0                                    | -12                                       | -37                           |
| **Total**             |         | **14**                                 | **0**                                | **30**                                    | **-22**                        |

---

## Task 3: Justification for the scores given

| Design No.                             | Objective            | Score Allocated | Justification for the Score                                                                                   |
|----------------------------------------|----------------------|------------------|----------------------------------------------------------------------------------------------------------------|
| **1 - Robotic Arm and Transporter**    | Safety               | 16               | This design provides safe loading, unloading and transport of boxes preventing almost all potential damages.   |
|                                        | Portability          | 6                | This design can be easily moved.                                                                              |
|                                        | Durability           | 9                | This design is quite durable and requires less maintenance since it has few moving parts.                     |
|                                        | Semi Automation      | -8               | This design is almost automatic; it can load, unload and transport the box automatically.                     |
|                                        | Navigation           | 0                | This design provides the transport along a specified path.                                                    |
|                                        | Transport Efficiency | -9               | This design can transport few/limited items at a time.                                                        |
| **2 - Claw Crane and Transporter**     | Safety               | 0                | Used as reference.                                                                                            |
|                                        | Portability          | 0                | Used as reference.                                                                                            |
|                                        | Durability           | 0                | Used as reference.                                                                                            |
|                                        | Semi Automation      | 0                | Used as reference.                                                                                            |
|                                        | Navigation           | 0                | Used as reference.                                                                                            |
|                                        | Transport Efficiency | 0                | Used as reference.                                                                                            |
| **3 - Scissor Lift and Conveyor Belt** | Safety               | 8                | This design almost meets the safety standards.                                                                |
|                                        | Portability          | -12              | This design cannot be moved; it has to be reconstructed if moved to another place.                            |
|                                        | Durability           | -9               | Since it has lots of moving parts it requires frequent maintenance.                                           |
|                                        | Semi Automation      | 8                | This design requires some human intervention increasing its semiautomatic condition.                          |
|                                        | Navigation           | 8                | This design transports the box in a predefined path.                                                           |
|                                        | Transport Efficiency | -18              | This design provides quick and simultaneous transport of multiple boxes in less time.                         |
| **4 - Pallet Jack and Transporter**    | Safety               | -8               | This design does not meet the safety standards and can damage the box.                                        |
|                                        | Portability          | 6                | This device is fairly easy to move.                                                                           |
|                                        | Durability           | 9                | It is durable since it has less moving parts.                                                                 |
|                                        | Semi Automation      | -8               | This design is almost manual.                                                                                 |
|                                        | Navigation           | -8               | This device does not follow any specific path; rather, the direction is assigned by the operator.             |
|                                        | Transport Efficiency | -9               | This design can transport limited loads at a slow rate in a given direction.                                  |

---

## Activity 2.1: Functional Clustering - Cargo Bot (Diagram)

![image](https://github.com/user-attachments/assets/59e0be78-5197-4a36-96f8-c694102ba898)


---

## Activity 3: Interaction Details Between Subsystems

### Subsystem List

| SL. No. | Subsystem       |
|--------:|-----------------|
| 1       | Load Unit       |
| 2       | Sense Unit      |
| 3       | Transport Unit  |
| 4       | Indicating Unit |

---

### Sensing Unit Interactions

| Interaction Type | Transport Unit | Load Unit | Indicating Unit |
|------------------|----------------|-----------|------------------|
| Spatial          |                |           | ✅                |
| Data             | ✅              | ✅         |                  |
| Material         |                |           |                  |

---

### Transport Unit Interactions

| Interaction Type | Sense Unit | Load Unit | Indicating Unit |
|------------------|------------|-----------|------------------|
| Spatial          | –          |           | ✅                |
| Data             | ✅          |           |                  |
| Material         |            | ✅         |                  |

---

### Loading Unit Interactions

| Interaction Type | Indicating Unit | Sense Unit | Transport Unit |
|------------------|------------------|------------|----------------|
| Spatial          | ✅                | ✅          | ✅              |
| Data             |                  | ✅          |                |
| Material         |                  |            | ✅              |

---

### Indicating Unit Interactions

| Interaction Type | Sensing Unit | Loading Unit | Transport Unit |
|------------------|---------------|---------------|----------------|
| Spatial          | ✅             | ✅             | ✅              |
| Data             | ✅             |               |                |
| Material         |                |               |                |
