# IVR Prompts for Utility Services Status System

This document provides the prompts for the Utility Services Status IVR System.

⭐ **At any point, the caller can press 9 to repeat the message or press the pound key (#) to go back.**

---

## E_Greeting
- **Prompt:** Welcome to the Utility Services Status System.

---

## User Authentication
- **E_AuthDOB:** Prompt – To explore utility service options, authenticate yourself by entering DOB in the format of MMDDYYYY.
- **confirmDOB:** Prompt - You entered [DOB]. Is this correct? Press 1 if this correct, Press 2 to re-enter your Date of Birth.  
- **E_AuthCustomerId:** Prompt – Enter the last 6 digits of customer ID.
- **confirmCustomerId:** Prompt - You entered [CustomerId]. Is this correct? Press 1 if this correct, Press 2 to re-enter your Customer Id.

---

## E_InitialMessage
- **Prompt:** Thank you. Please select from the following options:
  - Press 1 for Electricity Services
  - Press 2 for Water Supply Services
  - Press 3 for Gas Cylinder Services
  - Press 4 for Environmental Reports
  - Press 5 for Energy Saving Tips
  - Press 6 to raise a Service Complaint
  - Press 0 to speak with a general specialist

---

## E_ElectricityServices
- **Prompt:** You have selected Electricity Services. Please choose from the following options:
  - Press 1 for Connection details
  - Press 2 for Bill details
  - Press 3 for Maintenance Status
  - Press 4 for Energy Usage information
  - Press 0 to speak with a specialist

### Connection Details
- **Active:** Your electricity connection is active.  
- **Inactive:** Your electricity connection is inactive.

### Bill Details
- **Prompt:** Your last bill amount was [Amount] due on [Date]. For a detailed statement, please visit our website or speak to a specialist.

### Maintenance Outage
- **Scheduled Maintenance:** A scheduled maintenance is planned in your area on [Date]. For detailed information, press 0 to connect with an electricity specialist.  
- **No Maintenance:** There is currently no maintenance activity in your area.  
- **Unplanned Outage Resolved:** There was an unplanned electricity outage in your area earlier. The issue has now been resolved and services are fully restored.

### Energy Usage Summary
- **Prompt:** For energy usage information, please visit our website at [website address] or speak to a specialist for personalized tips. Press 5 for Energy Saving Tips.

---

## E_WaterSupplyServices
- **Prompt:** You have selected Water Supply Services. Please choose from the following options:
  - Press 1 for Water Connection details
  - Press 2 for Water Quality Information
  - Press 3 for Billing information
  - Press 0 to speak with a specialist

### Water Connection Details
- **Active:** Your water connection is active.  
- **Inactive:** Your water connection is inactive.

### Water Quality Report
- **Prompt:** The last water quality test in your area was conducted on [Date], and the next scheduled test is on [Date].  
  The water was found [safe/within acceptable limits/not compliant].  
  For the complete report or more details, press 0 to speak with a water supply specialist.

### Billing Information
- **Prompt:** For water billing information, your last bill amount was [Amount] due on [Date]. For a detailed statement, please speak to a specialist.

---

## E_GasCylinderServices
- **Prompt:** You have selected Gas Cylinder Services. Please choose from the following options:
  - Press 1 for Last Booking details
  - Press 2 for Next Booking slot
  - Press 3 for Usage Policy
  - Press 4 for Safety Tips
  - Press 0 to speak with a specialist

### Last Booking Status
- **Prompt:** Your last gas cylinder booking was on [Date].

### Next Booking Slot
- **Prompt:** The next available booking slot for a gas cylinder delivery is [Date]. If you need more information, visit our [website] or press 0 to speak with a specialist.

### Usage Policy
- **Prompt:** Your Policy- [PolicyInfo]. For more information on gas cylinder usage policy, please visit our website at [website address].

### Safety Tips
- **Prompt:** Always store your cylinder in a well-ventilated area away from heat sources.  
  Check for gas leaks regularly and never use a flame to detect leaks.  
  Ensure the regulator and hoses are in good condition, and turn off the cylinder valve when not in use.  
  Handle cylinders carefully and keep them upright at all times.  
  For important gas cylinder safety tips, in case of emergency, please call **[1800-2333-555]**.

---

## E_EnvironmentalReports
- **Prompt:** You have selected Environmental Reports. Please choose from the following options:
  - Press 1 for Air Quality Index
  - Press 2 for Water Pollution Levels
  - Press 3 for Noise Pollution Levels

### Air Quality Index
- **Prompt:** The current Air Quality Index in your area is [Index], which is considered [AQIStatus]. For detailed reports, please visit our website.

### Water Pollution Levels
- **Prompt:** The current water quality in your area is rated as [WaterStatus]. For detailed reports, please visit our website.

### Noise Pollution Levels
- **Prompt:** The latest noise pollution levels in your area are [Decibel] dB, which is considered [NoiseStatus]. For detailed reports, please visit our website.

---

## E_EnergySavingTips
- **Prompt:** Welcome to Energy Saving Tips.  
  - **Electricity:** Switch to energy-efficient LED bulbs to reduce power consumption, and turn off appliances completely instead of leaving them on standby.  
  - **Water:** Fix leaking taps promptly to prevent water and energy wastage, and use low-flow showerheads and faucets to reduce water heating needs.  
  - **Gas:** Cook with lids on pots to save gas and reduce cooking time, and regularly service your gas appliances to ensure efficient fuel use.

---

## E_ServiceComplaints
- **Prompt:** You have selected Service Complaints. Please choose the type of complaint you wish to raise:
  - Press 1 to raise an Electricity Service Complaint
  - Press 2 to raise a Water Supply Complaint
  - Press 3 to raise a Gas Cylinder Complaint
  - Press 0 to speak with a specialist

### Raise Electricity Service Complaint
- **Prompt:** Please describe your electricity service complaint after the tone. A specialist will review it and get back to you within 24 hours.

### Raise Water Supply Complaint
- **Prompt:** Please describe your water supply complaint after the tone. A specialist will review it and get back to you within 24 hours.

### Raise Gas Cylinder Complaint
- **Prompt:** Please describe your gas cylinder complaint after the tone. A specialist will review it and get back to you within 24 hours.

---

## General Specialist
- **Prompt:** Please hold while we connect you to a general specialist.

---

**No Match:** - That entry is not valid.
**No Input:** - I didn't get that.

---

### E_Error
- **Prompt:** There is an issue processing your request. This call is being connected to a specialist.