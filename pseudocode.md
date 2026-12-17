# Community Waste Collection & Recycling Reporting System — Pseudocode

```text
START

REPEAT
    DISPLAY “=== Welcome to the Community Waste Collection & Recycling System ===”
    DISPLAY “1. Report Waste”
    DISPLAY “2. Schedule Recycling Pickup”
    DISPLAY “3. Exit”
    INPUT choice

    IF choice = 1 THEN
        // Report Waste
        REPEAT
            INPUT location
            INPUT wasteType
            INPUT description

            IF location = “” OR wasteType = “” OR description = “” THEN
                DISPLAY “Missing details, please try again.”
                detailsComplete = FALSE
            ELSE
                detailsComplete = TRUE
            END IF
        UNTIL detailsComplete = TRUE

        reportID = GENERATE_REPORT_ID()
        SAVE_REPORT(reportID, location, wasteType, description)
        DISPLAY “Report submitted! Your Report ID is: “, reportID

        INPUT anotherRequest   // (“Y” or “N”)

    ELSE IF choice = 2 THEN
        // Schedule Recycling Pickup
        INPUT address
        INPUT recyclableType

        REPEAT
            INPUT preferredDate
            slotAvailable = CHECK_AVAILABILITY(preferredDate)

            IF slotAvailable = FALSE THEN
                DISPLAY “Date unavailable, please choose another date.”
            END IF
        UNTIL slotAvailable = TRUE

        CONFIRM_AND_SAVE_PICKUP(address, recyclableType, preferredDate)
        DISPLAY “Pickup confirmed for “, preferredDate

        INPUT anotherRequest   // (“Y” or “N”)

    ELSE IF choice = 3 THEN
        anotherRequest = “N”

    ELSE
        DISPLAY “Invalid option. Please select 1, 2, or 3.”
        anotherRequest = “Y”
    END IF

UNTIL anotherRequest = “N” OR anotherRequest = “n”

DISPLAY “Thank you for keeping the community clean!”

END
```


