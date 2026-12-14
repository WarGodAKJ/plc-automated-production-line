# CODESYS project files

[Project overview](../README.md) · [Sequence and signals](../docs/controls.md)

| Station | Native project | Earlier PLCopen XML | Global list |
| --- | --- | --- | --- |
| Punch | [Punch.project](native/Punch.project) | [Punch.xml](xml/Punch.xml) | `Punch_IO` |
| Robot arm | [Arm.project](native/Arm.project) | [Arm.xml](xml/Arm.xml) | `Arm_IO` |
| Color sorter | [Sorter.project](native/Sorter.project) | [Sorter.xml](xml/Sorter.xml) | `Sort_IO` |

The native files are copies of the submitted station projects with shorter filenames. The XML exports identify **CODESYS V3.5 SP21 Patch 2** and use the PLCopen TC6 2.0 schema. They preserve an earlier integration stage. For example, the sorter export includes counter logic and the spelling `Sort_PartAvaiable`. The recording shows the later timer branches. Check the native declarations before mapping any local and global variables.

## Review the programs

1. Open each native project separately in a compatible CODESYS installation. Check the device and library versions requested by the project.
2. In each application, locate the station program and the corresponding global list. Start with the punch transition networks, then the arm motion handshake and sorter timer branches.
3. For an independent look at a ladder network, import the corresponding XML into a separate scratch project. Compare its symbols against the native file before reusing any mapping.

## Reconstructing the simulation

The original run used three independently running SoftPLCs, OPC UA communication and one shared ProtoTwin scene. The scene, OPC UA runtime configuration and machine-specific connections are external dependencies. The repository does not include a standalone scene or a one-click replay environment.

For an equivalent lab setup, map each virtual sensor and actuator to its station, expose the shared status variables and bind the corresponding remote values to local mirrors. Use the [signal table](../docs/controls.md#signal-ownership) to check direction. Verify each station independently before connecting them.

| Integration check | Expected observation |
| --- | --- |
| Run one puck | Punch retracts before belt reversal. Pickup is acknowledged after lift. The selected chute receives the part. |
| Hold the sorter busy in the model | Arm waits for readiness before placing another puck. |
| Observe two consecutive pucks | The second starts at sorter entry while the first continues toward its chute. |
| Run a batch of ten | Count discharged parts, record elapsed time and log each manual intervention. Compare with the [scored runs](../docs/performance.md). |

The [recorded demonstration](../media/10-pucks.mp4) provides a reference for reviewing the sequence without the original lab environment.

