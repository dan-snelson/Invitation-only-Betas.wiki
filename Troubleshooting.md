## Property List Writer / Reader

Please ensure `filepath` is identical in both the [Extension Attribute](https://github.com/dan-snelson/Invitation-only-Betas/wiki/3.-Configuration:-Extension-Attributes) and the [Script](https://github.com/dan-snelson/Invitation-only-Betas/wiki/5.-Configuration:-Scripts#property-list-writer). For example:
`filepath="/Library/Preferences/org.churchofjesuschrist.plist"`

**Note:** When using `Property-List-Writer.sh` in Jamf Pro policies, also include the **Maintenance** payload, with the **Update Inventory** option enabled.

---