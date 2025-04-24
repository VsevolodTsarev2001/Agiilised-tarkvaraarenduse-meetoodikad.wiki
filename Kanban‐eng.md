# Applying the Kanban Method in the TrackFlow Logistics Project

---

## 1. Theoretical Background

### Meaning and Principles of Kanban

**Kanban** (from Japanese: *Kan* – "visible", *Ban* – "card" or "board") is a visual workflow management method that allows teams to track the progress of work and optimize the use of resources and workloads. Kanban helps reduce waste, improve transparency, and keep work flowing smoothly without interruptions.

Originally developed in Toyota's manufacturing system in the 1940s, Kanban was used to schedule parts deliveries based on the "just-in-time" principle. Today, Kanban is widely used in software development, service management, marketing, and logistics.

Kanban is not just a tool – it's a **mindset** that focuses on incremental improvement, team autonomy, and delivering value to the customer.

It is especially well-suited for complex and rapidly changing environments where priorities can shift daily. Its flexibility and transparency enable effective team collaboration and management.

#### Main Goals of Kanban:
- Increase transparency in the work process
- Achieve efficient workflow
- Reduce overload through WIP limits
- Continuous improvement
- Meet customer needs quickly and with high quality

#### Kanban Values:
1. **Transparency**
2. **Balance**
3. **Collaboration**
4. **Customer focus**
5. **Flow**
6. **Leadership**
7. **Understanding**
8. **Agreement**
9. **Respect**

### Core Principles of Kanban

1. **Visualization**
2. **WIP limits (Work In Progress)**
3. **Measuring and optimizing flow**
4. **Continuous improvement**
5. **Enhanced responsiveness to change**

### Kanban Board Elements Explained

- **Columns** – reflect stages of the work process (Backlog, To Do, In Progress, Done)
- **Cards** – each task is represented by a card containing key information
- **WIP limits** – e.g. In Progress: max 3 cards, ensuring focus and avoiding overload

### Definition of Done (DoD)

- Functional and tested code
- Documentation provided
- Approved by the client or Product Owner
- Meets quality standards
- Integrated into the system
- Reviewed and verified

---

## 2. Scrum vs Kanban – Comparison

| Aspect                | Scrum                                | Kanban                              |
|----------------------|---------------------------------------|--------------------------------------|
| **Structure**         | Strict framework, roles, and sprints | Flexible workflow management         |
| **Sprints**           | Yes (e.g., 2 weeks)                  | No, work is continuous                |
| **Roles**             | Scrum Master, PO, team               | No formal roles                      |
| **Changes**           | Not recommended during sprint        | Allowed at any time                  |
| **Planning**          | Story points, sprint planning        | Estimated work time, ongoing updates |
| **Focus**             | Sprint results                       | Continuous flow optimization         |
| **Tools**             | Jira, Scrum Board                    | Trello, Kanban Board                 |

---

## 3. Practical Application – TrackFlow Logistics

### Company Overview

**TrackFlow Logistics** operates international freight transport across Europe, managing 150 trucks and 10 logistics centers. The company aims to provide real-time tracking, optimized routing, and eco-friendly solutions.

### Project Goal

Develop a system that allows:
- Real-time GPS-based truck tracking
- Route calculation based on traffic and weather
- Dispatcher alerts in case of route deviations
- Customer interface showing shipment status and ETA

### Trello Board Structure

- **Backlog**
- **To Do**
- **In Progress** (WIP limit: 3)
- **Done**

### Example Tasks and Estimates

| Task                         | Description                                              | Time (h) | DoD Criteria                                                                      |
|------------------------------|----------------------------------------------------------|----------|------------------------------------------------------------------------------------|
| **Collect GPS Data**         | Save location and send to server                        | 8        | HTTPS, logging, tested with 3 scenarios                                            |
| **Route Optimization**       | Calculate best route in real time                       | 16       | Accurate ETA, tested with 5 different journeys                                     |
| **Alert System**             | Notify dispatcher of route deviation                    | 10       | <10s delay, includes truck ID and location                                         |
| **Customer Portal**          | Display shipment status and ETA                         | 12       | Status updates shown, ETA visible, tested with 3 different customer profiles       |

### Applying Definition of Done

Tasks are marked “Done” when:
- Code works and is tested
- Documentation is added
- Solution is integrated
- Approval is received
- Code Review is complete

---

## 4. Conclusion

Kanban proved to be the best approach for the TrackFlow project, where flexibility, visibility, and adaptability were essential.

✅ **Flexibility** – tasks can be added on the go  
✅ **Transparency** – everyone sees the project’s status  
✅ **WIP limits** – prevent overload and support focused work  
✅ **Definition of Done** – ensures quality and system integrity

Kanban enabled the team to work in flow mode, focusing on the most important aspect – **delivering value to the customer**.
