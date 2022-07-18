## View your device on the IoT Central Dashboard

1. Switch back to the Azure IoT Central web portal.
1. Select **Devices** from the IoT Central sidebar menu.
1. Select the **CO2 Monitor** template.
1. When your device enrolls into IoT Central, you may be prompted to **Refresh** the device list.
1. Select your device, the device details page will open to display the device telemetry.
1. Navigate the **About**, **Overview**, and **Raw data** tabs to familiarize yourself with IoT Central device view.

    ![This image shows the About, Overview and Raw Data tabs](media/iot_central_view_device.png)

## Create a Settings View

Create an IoT Central Settings View to set the CO2 alert level and altitude for the CO2 monitor.

1. From the device view page, select **Manage template**, then select **Edit template**.
1. Select **Views**.
    ![This image shows the views option in edit template](media/iot_central_edit_template_view.png)
1. Select **Editing device and cloud data**.
1. Name the form **Settings**.
1. Expand the **Properties**.
1. Select **CO2 alert level (ppm)**.
1. Select **Device altitude (meters)**.
1. Select **Add section**.
1. Select **Save**.
1. Select **Back**.
1. Select **Publish**.

    ![This image shows how to add a new form](media/iot_central_edit_template_add_form.png)

---

## Setting the CO2 alert level and device altitude

Navigate back to the IoT Central device view.

1. Select **Devices** from the IoT Central sidebar menu.
1. Select the **CO2 Monitor** template.
1. Select your device, the device details page will open to display the device telemetry.
1. Select the **Settings** tab.
1. Set the CO2 alert level to 400 ppm, and select **Save**. This low value should trigger the CO2 alert buzzer.
1. Set the CO2 alert level to a more realistic value like 800 pmm, and select **Save**. You can test CO2 alert levels by breathing on the CO2 sensor.
1. Set the device altitude to tune the CO2 measurements for your location.
