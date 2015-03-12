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

    {"rf_flow_id": "RTL_FLOW_ID_NOT_SET", 
     "type": "RFInfo", 
     "name": "RFInfo_in", 
     "rfinfo_pkt": {
         "spectrum_inverted": false, 
         "rf_center_freq": 50000000000.0, 
         "if_center_freq": 0.0, "capabilities": {
             "bw_range": {"max_val": 0.0, "values": [], "min_val": 0.0}, 
             "freq_range": {"max_val": 0.0, "values": [], "min_val": 0.0}}, 
     "ext_path_delays": [], 
     "rf_bandwidth": 100000000000.0, 
     "rf_flow_id": "RTL_FLOW_ID_NOT_SET", 
     "sensor": {
         "feed": {
             "polarization": "", 
             "name": "", 
             "freq_range": {
             "max_val": 0.0, 
             "values": [], "min_val": 0.0}}, 
         "collector": "", 
         "rx": "", 
         "mission": "", 
         "antenna": {
             "size": "", 
             "type": "", 
             "description": "", 
             "name": ""}},
     "additional_info": []}}

Tuners are somewhat different since allocation IDs determine the result of the attribute calls.  Navigating to `DigitalTuner_in` provides a list of `active_allocation_ids`, a list of requested IDs in `allocations` and any `tuner_statuses` available:

    {"direction": "Provides",
     "name": "DigitalTuner_in",
     "active_allocation_ids": ["derp"],
     "idl": {
        "namespace": "FRONTEND",
        "version": ":1.0",
        "type": "DigitalTuner"},
     "allocations": [],
     "repId": "IDL:FRONTEND/DigitalTuner:1.0",
     "tuner_statuses": [[{
        "scaType": "simple", "id": "FRONTEND::tuner_status::tuner_type", "value": "RX_DIGITIZER"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::bandwidth", "value": 2000000.0}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::sample_rate", "value": 2000000.0}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::group_id", "value": ""}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::available_sample_rate", "value": "28126.00-2560000.00"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::enabled", "value": true}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::allocation_id_csv", "value": "derp"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::available_gain", "value": "0.00-49.60"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::rf_flow_id", "value": "RTL_FLOW_ID_NOT_SET"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::complex", "value": true}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::tuner_number", "value": 0}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::available_frequency", "value": "24000000.00-1766000000.00"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::gain", "value": 0.0}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::center_frequency", "value": 89500000.0}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::stream_id", "value": "tuner_freq_101100000_Hz_dc7c704f-d551-4562-a454-893909a71c22"}, {
        "scaType": "simple", "id": "FRONTEND::tuner_status::agc", "value": true}]]}

Using an allocation ID, in this example, `derp`, results in populating the `allocations` list:

    "allocations": [
        {"id": "derp", "value": [
            {"id": "tuner_agc_enable", "value": true}, 
            {"id": "tuner_control", "value": "RX_DIGITIZER"}, 
            {"id": "tuner_reference_source", "value": "NOT_SUPPORTED"}, 
            {"id": "tuner_bandwidth", "value": 2000000.0}, 
            {"id": "tuner_output_sample_rate", "value": 2000000.0}, 
            {"id": "tuner_rf_flow_id", "value": "RTL_FLOW_ID_NOT_SET"}, 
            {"id": "tuner_enable", "value": true}, 
            {"id": "tuner_device_control", "value": true}, 
            {"id": "tuner_gain", "value": 0.0}, 
            {"id": "tuner_group_id", "value": ""}, 
            {"id": "tuner_status", "value": [
                {"scaType": "simple", "id": "FRONTEND::tuner_status::agc", "value": true}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::allocation_id_csv", "value": "derp"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::available_frequency", "value": "24000000.00-1766000000.00"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::available_gain", "value": "0.00-49.60"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::available_sample_rate", "value": "28126.00-2560000.00"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::bandwidth", "value": 2000000.0}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::center_frequency", "value": 89500000.0}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::complex", "value": true}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::enabled", "value": true}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::gain", "value": 0.0}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::group_id", "value": ""}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::rf_flow_id", "value": "RTL_FLOW_ID_NOT_SET"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::sample_rate", "value": 2000000.0}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::tuner_number", "value": 0}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::tuner_type", "value": "RX_DIGITIZER"}, 
                {"scaType": "simple", "id": "FRONTEND::tuner_status::stream_id", "value": "tuner_freq_101100000_Hz_dc7c704f-d551-4562-a454-893909a71c22"}]}, 
            {"id": "tuner_center_frequency", "value": 89500000.0}
            ]
        }]

These represent the various `getAttributeName(allocationID)` calls defined in `TunerControl.idl`.  

For an example control panel using allocation and tuning in this fork of rest-python, see `client/examples/fei-tuner`.