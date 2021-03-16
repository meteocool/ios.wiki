# Pre-Release ToDo

For the 'meteocool' target in Xcode:

1) Check whether target has the correct development team set: `4L2672L4VX`
2) Verify if bundle identifier is set to `org.frcy.app.meteocool`
3) Verify if this *one* app group is set for the target: `group.org.frcy.app.meteocool`
4) Check if background modes has two capabilities set: *Location Updates* and *Remote Notifications*
5) Check if _Push Notifications_ entitlement is set
6) Bump bundle build number +1 (Main App, NotificationService, NotificationContent)
7) (For non-Testflight Release: Bump version minor number)


# Onboarding Accessilibity Test-Cases

1) iPhone SE with Largest Font Size
2) iPhone SE with Normal Font Size
3) iPad with Normal Font Size
4) iPad with Largest Font