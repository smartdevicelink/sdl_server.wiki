# HMI Levels
An HMI Level describes the state of an application.  Resources are granted to an application based on its current state.  While some resources are granted automatically to an application in a specific HMI Level, many can be controlled by the policy table.

| Level | Value | Short Description |
|-------|-------|-------------------|
| Full | 0 | Application has access to the HMI supported resources: UI, VR, TTS, audio system etc. |
| Limited | 1 | Application has access to the audio system only. |
| Background | 2 | Allowed to send RPCs according to the Policy Table rules. |
| None | 3 | Application has no access to HMI supported resources. |
