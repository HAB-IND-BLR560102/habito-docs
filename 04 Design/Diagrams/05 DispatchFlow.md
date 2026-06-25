

```mermaid
flowchart LR

A["1<br/>Booking Created<br/>(Customer)"]

B["2<br/>Dispatch Requested<br/>(Booking Service)"]

C["3<br/>Find Eligible Workers<br/>(Dispatch Service)"]

D["4<br/>Send Offer To<br/>Nearest Worker<br/>(Real-time)"]

E["5<br/>Worker Receives<br/>Offer"]

F{"6<br/>Worker Responds<br/><br/>ACCEPT<br/>REJECT<br/>TIMEOUT"}

G["7<br/>Assignment Locked<br/>(Booking Assigned)"]

H["8<br/>Customer & Worker<br/>Notified"]

I["9<br/>Worker Starts Journey<br/>(Check-in)"]

J["10<br/>Job Completed<br/>(Check-out)"]

K["11<br/>Customer Rates<br/>& Reviews"]

L["12<br/>Try Next Worker<br/>(Repeat Steps 4-6)"]

A --> B
B --> C
C --> D
D --> E
E --> F

F -->|ACCEPT| G

G --> H
H --> I
I --> J
J --> K

F -->|REJECT| L
F -->|TIMEOUT| L

L -.-> C

classDef booking fill:#E8F1FF,stroke:#4A90E2,color:#000;
classDef dispatch fill:#E8FFF1,stroke:#27AE60,color:#000;
classDef worker fill:#FFF4E5,stroke:#F39C12,color:#000;
classDef retry fill:#FFECEC,stroke:#E74C3C,color:#000;

class A,B booking;
class C,D,G,H dispatch;
class E,F,I,J,K worker;
class L retry;
```