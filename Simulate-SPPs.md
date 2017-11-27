## Simulate systems of FMUs with SSP `experimental`

FMPy provides experimental support for SSP (System Structure and Parameterization), a standard currently developed as a [Modelica Association Project](https://www.modelica.org/projects#ssp).

This example demonstrates how to simulate a system of three FMUs provided as an SSP file. The system consists of the PID_Controller example from the Modelica Standard Library exported as `Reference.fmu`, `Controller.fmu` and `Drivetrain.fmu`

![ControlledDrivetrain Diagram](ControlledDrivetrain_diagram.png)

The system is described by the `SystemStructure.ssd`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<SystemStructureDescription xmlns="http://www.pmsf.net/xsd/SystemStructureDescriptionDraft" version="Draft20170606" name="ControlledDrivetrain">
    <System name="ControlledDrivetrain">
        <Elements>
            <Component type="application/x-fmu-sharedlibrary" source="resources/Controller.fmu" name="controller">
                <Connectors>
                    <Connector name="u_s" kind="input"/>
                    <Connector name="u_m" kind="input"/>
                    <Connector name="y" kind="output"/>
                </Connectors>
            </Component>
            <Component type="application/x-fmu-sharedlibrary" source="resources/Drivetrain.fmu" name="drivetrain">
                <Connectors>
                    <Connector name="tau" kind="input"/>
                    <Connector name="w" kind="output"/>
                </Connectors>
            </Component>
            <Component type="application/x-fmu-sharedlibrary" source="resources/Reference.fmu" name="reference">
                <Connectors>
                    <Connector name="y" kind="output"/>
                </Connectors>
            </Component>
        </Elements>
        <Connections>
            <Connection startElement="reference" startConnector="y" endElement="controller" endConnector="u_s"/>
            <Connection startElement="drivetrain" startConnector="w" endElement="controller" endConnector="u_m"/>
            <Connection startElement="controller" startConnector="y" endElement="drivetrain" endConnector="tau"/>
        </Connections>
    </System>
</SystemStructureDescription>
```

On the command line change to a temporary directory and enter

```shell
python -m fmpy.ssp.examples.controlled_drivetrain
```

to automatically download and simulate the [ControlledDrivetrain.ssp](ControlledDrivetrain.ssp) and plot the results.

![ControlledDrivetrain Results](ControlledDrivetrain_results.png)
