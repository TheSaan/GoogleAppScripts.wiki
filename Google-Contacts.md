#Functionalities
##Add Companies Data to every contact in the companies' group
By adding a contact containing all company data needed. the function applies this data to all other contacts in the group. The source contact gets identified by adding "**source**" to the _NOTES_ field.
The App looks in every contact group for such a source contact.

* Currently added Data
    * Companies address in format "Work(Company) -> Address"
    * Companies Name

**NOTE:** If there is already a business address available, it won't get deleted! There is a check for it.

**NOTE:** Currently the App doesn't check if more than one source contact is available in the group! (gets added soon)

**Further Functions:**
* Check if the source address has changed and apply the new address
* check for multiple source contacts