# SelfDrivingCar
I trained a convolutional neural network (CNN) to map raw pixels from a single front-facing camera directly to steering commands. With minimum training data from humans, the system learns to drive in presence of other cars with broken or solid lane markings on a track. Our toy scale self-driving car also recognizes different road signs using haar cascade classifier.

<img src="IMG_2310.JPG" alt="The toy-scale self-driving car prototype on a test track" width="60%">

## How it works

```mermaid
flowchart LR
    subgraph CAR["Toy car (Raspberry Pi)"]
        CAM["Camera<br/>raspi/stream_client.py"]
        MOT["Motors via GPIO<br/>raspi/car.py"]
    end
    subgraph PC["Laptop"]
        STR["Streaming.py<br/>receive frames, resize to 128x128,<br/>Haar stop-sign check (stop.py)"]
        COL["Collecting_Data.py<br/>keyboard drive commands<br/>+ frame_record.txt"]
        TRN["training.py<br/>Keras CNN"]
        MOD["best_autopilot(with_Car).hdf5<br/>camera frame to steering"]
    end
    CAM -->|"video over TCP, port 8081"| STR
    COL -->|"forw, left, righ, reve, brak"| MOT
    COL --> TRN --> MOD
    MOD -.->|"steering"| MOT
```

Human driving is recorded as frames plus commands, the CNN learns the mapping, and the trained model replaces the human.




## Prototype notes

This is an early prototype. Camera frames -> CNN -> steering prediction.

Limitations: prototype scale, lighting and dataset size affect performance and generalisation.
