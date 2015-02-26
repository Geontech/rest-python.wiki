## Background

The original rest-python repo gave us all a great launch pad at the server-side for building restful interfaces, but lacked some abilities for managing and controlling FEI Devices.  The first order of business then was to add `configure`, `allocate`, and `deallocate` capabilities.  The second, specialized port handlers for FEI.

## New Convention

The `fei.py` package was added to support fetching properties from Frontend Interface `Provides` ports.  Additionally the `pyrest.py` and `redhawk-config-service.js` were tweaked to support the additional handlers.  This has led to a naming convention for ports:

* Tuners: `TEXT`Tuner`DIRECTION`
* GPS: GPS`DIRECTION`  (`DIRECTION` is optional and `GPS` can be lower-case)
* RFInfo: RFInfo`DIRECTION`
* RFSource: RFSource`DIRECTION`
* NavData: NavData`DIRECTION`

For example, a digital tuner port would be `DigitalTuner_in`, as the current REDHAWK 1.10.x wizard will default.

## Viewing from /redhawk/rest

Access these additional handlers by navigating to your Device's URL under `ports` followed by the port name.  For example with the RTL2832U device in the rtlNode (found on [redhawksdr](http://github.com/redhawksdr)), the server response for `http://.../ports/RFInfo_in` is:

    {"rf_flow_id": "RTL_FLOW_ID_NOT_SET", "type": "RFInfo", "name": "RFInfo_in", "rfinfo_pkt": {"spectrum_inverted": false, "rf_center_freq": 50000000000.0, "if_center_freq": 0.0, "capabilities": {"bw_range": {"max_val": 0.0, "values": [], "min_val": 0.0}, "freq_range": {"max_val": 0.0, "values": [], "min_val": 0.0}}, "ext_path_delays": [], "rf_bandwidth": 100000000000.0, "rf_flow_id": "RTL_FLOW_ID_NOT_SET", "sensor": {"feed": {"polarization": "", "name": "", "freq_range": {"max_val": 0.0, "values": [], "min_val": 0.0}}, "collector": "", "rx": "", "mission": "", "antenna": {"size": "", "type": "", "description": "", "name": ""}}, "additional_info": []}}

Tuners are somewhat different since allocation IDs determine the result of the attribute calls.  Navigating to `DigitalTuner_in` provides a list of `active_allocation_ids` as well as each as an empty attribute (here, `My_Allocation_Id`:

    {"direction": "Provides", "name": "DigitalTuner_in", "My_Allocation_Id": {}, "active_allocation_ids": ["My_Allocation_Id"], "idl": {"namespace": "FRONTEND", "version": ":1.0", "type": "DigitalTuner"}, "repId": "IDL:FRONTEND/DigitalTuner:1.0"}

Using an allocation ID, results in populating the attribute in the port description:

    {"direction": "Provides", "name": "DigitalTuner_in", "My_Allocation_Id": {"tuner_agc_enable": true, "tuner_control": "RX_DIGITIZER", "tuner_reference_source": "NOT_SUPPORTED", "tuner_bandwidth": 2000000.0, "tuner_output_sample_rate": 2000000.0, "tuner_rf_flow_id": "RTL_FLOW_ID_NOT_SET", "tuner_enable": true, "tuner_device_control": true, "tuner_gain": 0.0, "tuner_group_id": "", "tuner_status": [{"scaType": "simple", "id": "FRONTEND::tuner_status::agc", "value": true}, {"scaType": "simple", "id": "FRONTEND::tuner_status::allocation_id_csv", "value": "My_Allocation_Id"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::available_frequency", "value": "24000000.00-1766000000.00"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::available_gain", "value": "0.00-49.60"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::available_sample_rate", "value": "28126.00-2560000.00"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::bandwidth", "value": 2000000.0}, {"scaType": "simple", "id": "FRONTEND::tuner_status::center_frequency", "value": 88500000.0}, {"scaType": "simple", "id": "FRONTEND::tuner_status::complex", "value": true}, {"scaType": "simple", "id": "FRONTEND::tuner_status::enabled", "value": true}, {"scaType": "simple", "id": "FRONTEND::tuner_status::gain", "value": 0.0}, {"scaType": "simple", "id": "FRONTEND::tuner_status::group_id", "value": ""}, {"scaType": "simple", "id": "FRONTEND::tuner_status::rf_flow_id", "value": "RTL_FLOW_ID_NOT_SET"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::sample_rate", "value": 2000000.0}, {"scaType": "simple", "id": "FRONTEND::tuner_status::tuner_number", "value": 0}, {"scaType": "simple", "id": "FRONTEND::tuner_status::tuner_type", "value": "RX_DIGITIZER"}, {"scaType": "simple", "id": "FRONTEND::tuner_status::stream_id", "value": "tuner_freq_88500000_Hz_55c3380b-7ce9-4810-a2ad-445fe9cac902"}], "tuner_center_frequency": 88500000.0}, "active_allocation_ids": ["My_Allocation_Id"], "idl": {"namespace": "FRONTEND", "version": ":1.0", "type": "DigitalTuner"}, "repId": "IDL:FRONTEND/DigitalTuner:1.0"}

_Why?_ At this time it's purely for convenience at the client-side since the basic RedhawkDevice factory performs an `extend` (shallow copy) of incoming data for the whole device (in fact, all of the factories do this).  So by keeping Device updates packaged in this manner allows for fields to be populated more easily.

These represent the various `getAttributeName(allocationID)` calls defined in `TunerControl.idl`.  Each attribute can individually be indexed with the allocation ID by appending it to the URL, for example:

    `.../DigitalTuner_in/RTL_FM_Waveform_028_114236932/tuner_output_sample_rate`

Will result in the more concise structure:

    {"direction": "Provides", "name": "DigitalTuner_in", "My_Allocation_Id": {"tuner_output_sample_rate": 2000000.0}, "active_allocation_ids": ["My_Allocation_Id"], "idl": {"namespace": "FRONTEND", "version": ":1.0", "type": "DigitalTuner"}, "repId": "IDL:FRONTEND/DigitalTuner:1.0"}