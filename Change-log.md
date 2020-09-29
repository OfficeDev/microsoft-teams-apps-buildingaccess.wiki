
To support the current updates. Please manually add the following columns to the existing SharePoint lists:-

1. **BAR_Requests** list

| Column Name | Type |
| -- | -- |
| TimeSlot| Single Line of Text |


2. **BAR_AppSettings** list

| Column Name | Type |
| -- | -- |
| SelectAlternateApprover| Yes/No |

3. **BAR_Buildings** list

| Column Name | Type |
| -- | -- |
| DefaultApproverEmailId| Single Line of Text |

Please manually add the following SharePoint List:-

1. **BAR_TimeSlots** list

| Column Name | Type |
| -- | -- |
| Title | Single Line of Text |


### Building Admin App

1. A building specific approver can now be added for each building. Based on request from retail customers where they needed store specific approver that wasn&#39;t a direct manager. This is in addition to the direct manager approver functionality provided in v1.
2. User can also pick any alternate approver while submitting the request. Organizations can turn off this ability in the admin app.
3. Ability to configure timeslots as per preference _(out of the box ships with Morning and Evening timeslots for reservation and the Admin app allows a max of 24 timeslots per day so you can get provide hourly reservations if needed_)

### Building Access App

1. Users can select a range of dates while submitting a building access request.
2. Users can request access for a particular time slot in the day rather than requesting access for the entire day.
3. Users can select an alternate person as the approver before submitting the access request (assuming the feature is turned on in the admin settings)
4. A calendar entry will be created for the user once the request is approved. This will include the access request details.
5. Users will need to re-attest the health question responses at the time of check in for unmonitored (unrestricted access) buildings.

### Building Security App

1. Security personnel will need to re-attest the health question responses on the requestor&#39;s behalf at the time of checking in the requestor for monitored (restricted access) buildings.
2. Home page metrics can now be broken down slot wise

### BARNotifyApprover Power Automate

1. Name of the time slot added for Adaptive Cards.

### BARCalenderReservation Power Automate

This is a new flow that needs to be created. The flow is used to create Calendar reservation for requested dates in Outlook Calendar.

### DeploySPLists Power Automate

Power Automate now adds three new columns to the SharePoint list, i.e. RequestorGuid, ApproverGuid, SecurityApproverGuid.