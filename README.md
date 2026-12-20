# Dharun
waste-collection-municipal-management
# Waste Collection and Municipal Complaint Management System
C Programming Mini Project (Project 15 | Assignment 2)

A menu-driven C application for managing municipal waste collection services,
public complaints, vehicle assignments, collection schedules, complaint status
updates, and area-wise reports with file-based persistence.

## Core Concepts Covered
- Arrays, Functions, and Pointers
- Structures and Tagged Unions
- File Handling (`FILE *`, `fopen`, `fclose`, read/write operations)
- Storage Classes (`auto`, `register`, `static`, `extern`)

## Build & Run
gcc main.c complaint.c vehicle.c schedule.c report.c config.c -o municipal
# Windows: municipal.exe
# Linux/macOS: ./municipal
Author## : Dharun Baskar

#include <stdio.h>
#include <string.h>

#define MAX_COMPLAINTS 100
#define MAX_VEHICLES 50
#define MAX_SCHEDULES 100

// EXTERN: Shared configuration variable
int maxComplaints = MAX_COMPLAINTS;
extern int maxComplaints;

// UNION: Alternative location details
union Location
{
    char streetAddress[100];

    struct
    {
        float latitude;
        float longitude;
    } gps;
};

// STRUCTURE: Complaint details
struct Complaint
{
    int complaintID;
    char citizenName[50];
    char area[50];
    char description[100];
    int status;

    int locationType;
    union Location location;
};

// STRUCTURE: Vehicle details
struct Vehicle
{
    int vehicleID;
    char vehicleNumber[20];
    char driverName[50];
    int capacity;
    int availability;
};

// STRUCTURE: Collection schedule
struct CollectionSchedule
{
    int scheduleID;
    char area[50];
    char collectionDate[20];
    char collectionTime[20];
    int vehicleID;
};

// ARRAYS
struct Complaint complaints[MAX_COMPLAINTS];
struct Vehicle vehicles[MAX_VEHICLES];
struct CollectionSchedule schedules[MAX_SCHEDULES];

int complaintCount = 0;
int vehicleCount = 0;
int scheduleCount = 0;

// FUNCTION DECLARATIONS
void registerComplaint(void);
void displayComplaints(void);
void searchComplaint(void);
void addVehicle(void);
void displayVehicles(void);
void addSchedule(void);
void assignVehicle(void);
void updateStatus(void);
void generateAreaReport(void);
void saveRecords(void);
void loadRecords(void);
void countComplaint(void);

// STATIC STORAGE CLASS
void countComplaint(void)
{
    static int count = 0;
    count++;

    printf("\nTotal complaints registered: %d\n", count);
}

// 1. REGISTER COMPLAINT
void registerComplaint(void)
{
    if (complaintCount >= maxComplaints)
    {
        printf("\nComplaint storage is full!\n");
        return;
    }

    struct Complaint *c = &complaints[complaintCount];

    c->complaintID = 1001 + complaintCount;

    printf("\nEnter Citizen Name: ");
    scanf(" %49[^\n]", c->citizenName);

    printf("Enter Area Name: ");
    scanf(" %49[^\n]", c->area);

    printf("Enter Complaint Description: ");
    scanf(" %99[^\n]", c->description);

    printf("\nLocation Type:\n");
    printf("1. Street Address\n");
    printf("2. GPS Coordinates\n");
    printf("Enter choice: ");
    scanf("%d", &c->locationType);

    if (c->locationType == 1)
    {
        printf("Enter Street Address: ");
        scanf(" %99[^\n]", c->location.streetAddress);
    }
    else if (c->locationType == 2)
    {
        printf("Enter Latitude: ");
        scanf("%f", &c->location.gps.latitude);

        printf("Enter Longitude: ");
        scanf("%f", &c->location.gps.longitude);
    }
    else
    {
        printf("Invalid location type!\n");
        return;
    }

    c->status = 0;

    complaintCount++;

    printf("\nComplaint registered successfully!");
    printf("\nComplaint ID: %d\n", c->complaintID);

    countComplaint();
}

// 2. DISPLAY ALL COMPLAINTS
void displayComplaints(void)
{
    int i;

    if (complaintCount == 0)
    {
        printf("\nNo complaints available.\n");
        return;
    }

    printf("\n--------- COMPLAINT DETAILS ---------\n");

    for (i = 0; i < complaintCount; i++)
    {
        printf("\nComplaint ID: %d",
               complaints[i].complaintID);

        printf("\nCitizen Name: %s",
               complaints[i].citizenName);

        printf("\nArea: %s",
               complaints[i].area);

        printf("\nDescription: %s",
               complaints[i].description);

        printf("\nStatus: ");

        switch (complaints[i].status)
        {
            case 0:
                printf("Pending");
                break;

            case 1:
                printf("In Progress");
                break;

            case 2:
                printf("Completed");
                break;
        }

        if (complaints[i].locationType == 1)
        {
            printf("\nAddress: %s",
                   complaints[i].location.streetAddress);
        }
        else
        {
            printf("\nLatitude: %.4f",
                   complaints[i].location.gps.latitude);

            printf("\nLongitude: %.4f",
                   complaints[i].location.gps.longitude);
        }

        printf("\n-----------------------------------\n");
    }
}

// 3. SEARCH COMPLAINT
void searchComplaint(void)
{
    int id, i;

    printf("\nEnter Complaint ID: ");
    scanf("%d", &id);

    for (i = 0; i < complaintCount; i++)
    {
        if (complaints[i].complaintID == id)
        {
            printf("\nComplaint Found!");
            printf("\nCitizen: %s", complaints[i].citizenName);
            printf("\nArea: %s", complaints[i].area);
            printf("\nDescription: %s", complaints[i].description);
            printf("\nStatus Code: %d\n", complaints[i].status);
            return;
        }
    }

    printf("\nComplaint not found!\n");
}

// 4. ADD MUNICIPAL VEHICLE
void addVehicle(void)
{
    if (vehicleCount >= MAX_VEHICLES)
    {
        printf("\nVehicle storage is full!\n");
        return;
    }

    struct Vehicle *v = &vehicles[vehicleCount];

    v->vehicleID = 101 + vehicleCount;

    printf("\nEnter Vehicle Number: ");
    scanf(" %19s", v->vehicleNumber);

    printf("Enter Driver Name: ");
    scanf(" %49[^\n]", v->driverName);

    printf("Enter Vehicle Capacity (kg): ");
    scanf("%d", &v->capacity);

    v->availability = 1;

    vehicleCount++;

    printf("\nVehicle added successfully!\n");
}

// 5. DISPLAY VEHICLES
void displayVehicles(void)
{
    int i;

    printf("\n--------- VEHICLE DETAILS ---------\n");

    for (i = 0; i < vehicleCount; i++)
    {
        printf("\nVehicle ID: %d", vehicles[i].vehicleID);
        printf("\nVehicle Number: %s", vehicles[i].vehicleNumber);
        printf("\nDriver: %s", vehicles[i].driverName);
        printf("\nCapacity: %d kg", vehicles[i].capacity);

        printf("\nAvailability: %s\n",
               vehicles[i].availability ? "Available" : "Assigned");
    }
}

// 6. CREATE COLLECTION SCHEDULE
void addSchedule(void)
{
    if (scheduleCount >= MAX_SCHEDULES)
    {
        printf("\nSchedule storage is full!\n");
        return;
    }

    struct CollectionSchedule *s = &schedules[scheduleCount];

    s->scheduleID = 201 + scheduleCount;

    printf("\nEnter Area Name: ");
    scanf(" %49[^\n]", s->area);

    printf("Enter Collection Date (DD-MM-YYYY): ");
    scanf(" %19s", s->collectionDate);

    printf("Enter Collection Time: ");
    scanf(" %19s", s->collectionTime);

    s->vehicleID = 0;

    scheduleCount++;

    printf("\nCollection schedule created successfully!\n");
}

// 7. ASSIGN VEHICLE
void assignVehicle(void)
{
    int sid, vid, i, j;

    printf("\nEnter Schedule ID: ");
    scanf("%d", &sid);

    printf("Enter Vehicle ID: ");
    scanf("%d", &vid);

    for (i = 0; i < scheduleCount; i++)
    {
        if (schedules[i].scheduleID == sid)
        {
            for (j = 0; j < vehicleCount; j++)
            {
                if (vehicles[j].vehicleID == vid)
                {
                    if (vehicles[j].availability == 0)
                    {
                        printf("\nVehicle is already assigned!\n");
                        return;
                    }

                    schedules[i].vehicleID = vid;
                    vehicles[j].availability = 0;

                    printf("\nVehicle assigned successfully!\n");
                    return;
                }
            }

            printf("\nVehicle ID not found!\n");
            return;
        }
    }

    printf("\nSchedule ID not found!\n");
}

// 8. UPDATE COMPLAINT STATUS
void updateStatus(void)
{
    int id, status, i;

    printf("\nEnter Complaint ID: ");
    scanf("%d", &id);

    for (i = 0; i < complaintCount; i++)
    {
        if (complaints[i].complaintID == id)
        {
            printf("\n0. Pending");
            printf("\n1. In Progress");
            printf("\n2. Completed");

            printf("\nEnter New Status: ");
            scanf("%d", &status);

            if (status >= 0 && status <= 2)
            {
                complaints[i].status = status;
                printf("\nComplaint status updated successfully!\n");
            }
            else
            {
                printf("\nInvalid status!\n");
            }

            return;
        }
    }

    printf("\nComplaint not found!\n");
}

// 9. AREA-WISE REPORT
void generateAreaReport(void)
{
    int i, j;
    int total, pending, progress, completed;

    if (complaintCount == 0)
    {
        printf("\nNo complaint records available.\n");
        return;
    }

    printf("\n--------- AREA-WISE REPORT ---------\n");

    for (i = 0; i < complaintCount; i++)
    {
        int alreadyCounted = 0;

        // REGISTER STORAGE CLASS
        for (register int k = 0; k < i; k++)
        {
            if (strcmp(complaints[i].area,
                       complaints[k].area) == 0)
            {
                alreadyCounted = 1;
                break;
            }
        }

        if (alreadyCounted)
            continue;

        total = pending = progress = completed = 0;

        for (j = 0; j < complaintCount; j++)
        {
            if (strcmp(complaints[i].area,
                       complaints[j].area) == 0)
            {
                total++;

                if (complaints[j].status == 0)
                    pending++;

                else if (complaints[j].status == 1)
                    progress++;

                else if (complaints[j].status == 2)
                    completed++;
            }
        }

        printf("\nArea: %s", complaints[i].area);
        printf("\nTotal Complaints: %d", total);
        printf("\nPending: %d", pending);
        printf("\nIn Progress: %d", progress);
        printf("\nCompleted: %d\n", completed);
    }
}

// 10. SAVE RECORDS USING FILE HANDLING
void saveRecords(void)
{
    FILE *fp;
    int i;

    fp = fopen("complaints.txt", "w");

    if (fp == NULL)
    {
        printf("\nError opening complaints file!\n");
        return;
    }

    for (i = 0; i < complaintCount; i++)
    {
        struct Complaint *c = &complaints[i];

        fprintf(fp, "%d|%s|%s|%s|%d|%d|",
                c->complaintID,
                c->citizenName,
                c->area,
                c->description,
                c->status,
                c->locationType);

        if (c->locationType == 1)
        {
            fprintf(fp, "%s\n", c->location.streetAddress);
        }
        else
        {
            fprintf(fp, "%.4f|%.4f\n",
                    c->location.gps.latitude,
                    c->location.gps.longitude);
        }
    }

    fclose(fp);

    fp = fopen("vehicles.txt", "w");

    if (fp == NULL)
    {
        printf("\nError opening vehicles file!\n");
        return;
    }

    for (i = 0; i < vehicleCount; i++)
    {
        fprintf(fp, "%d|%s|%s|%d|%d\n",
                vehicles[i].vehicleID,
                vehicles[i].vehicleNumber,
                vehicles[i].driverName,
                vehicles[i].capacity,
                vehicles[i].availability);
    }

    fclose(fp);

    fp = fopen("schedules.txt", "w");

    if (fp == NULL)
    {
        printf("\nError opening schedules file!\n");
        return;
    }

    for (i = 0; i < scheduleCount; i++)
    {
        fprintf(fp, "%d|%s|%s|%s|%d\n",
                schedules[i].scheduleID,
                schedules[i].area,
                schedules[i].collectionDate,
                schedules[i].collectionTime,
                schedules[i].vehicleID);
    }

    fclose(fp);

    printf("\nAll records saved successfully!\n");
}

// 11. LOAD COMPLAINT RECORDS
void loadRecords(void)
{
    FILE *fp;
    struct Complaint *c;

    fp = fopen("complaints.txt", "r");

    if (fp == NULL)
        return;

    while (complaintCount < MAX_COMPLAINTS)
    {
        c = &complaints[complaintCount];

        if (fscanf(fp, "%d|%49[^|]|%49[^|]|%99[^|]|%d|%d|",
                   &c->complaintID,
                   c->citizenName,
                   c->area,
                   c->description,
                   &c->status,
                   &c->locationType) != 6)
            break;

        if (c->locationType == 1)
        {
            if (fscanf(fp, "%99[^\n]\n",
                       c->location.streetAddress) != 1)
                break;
        }
        else if (c->locationType == 2)
        {
            if (fscanf(fp, "%f|%f",
                       &c->location.gps.latitude,
                       &c->location.gps.longitude) != 2)
                break;

            fscanf(fp, "\n");
        }
        else
            break;

        complaintCount++;
    }

    fclose(fp);

    // LOAD VEHICLE RECORDS
    fp = fopen("vehicles.txt", "r");

    if (fp != NULL)
    {
        while (vehicleCount < MAX_VEHICLES &&
               fscanf(fp, "%d|%19[^|]|%49[^|]|%d|%d",
                      &vehicles[vehicleCount].vehicleID,
                      vehicles[vehicleCount].vehicleNumber,
                      vehicles[vehicleCount].driverName,
                      &vehicles[vehicleCount].capacity,
                      &vehicles[vehicleCount].availability) == 5)
        {
            vehicleCount++;
        }

        fclose(fp);
    }

    // LOAD SCHEDULE RECORDS
    fp = fopen("schedules.txt", "r");

    if (fp != NULL)
    {
        while (scheduleCount < MAX_SCHEDULES &&
               fscanf(fp, "%d|%49[^|]|%19[^|]|%19[^|]|%d",
                      &schedules[scheduleCount].scheduleID,
                      schedules[scheduleCount].area,
                      schedules[scheduleCount].collectionDate,
                      schedules[scheduleCount].collectionTime,
                      &schedules[scheduleCount].vehicleID) == 5)
        {
            scheduleCount++;
        }

        fclose(fp);
    }

    printf("\nPrevious records loaded successfully!\n");
}

// MAIN FUNCTION
int main(void)
{
    int choice;

    auto int running = 1;

    loadRecords();

    while (running)
    {
        printf("\n========================================");
        printf("\n WASTE COLLECTION AND MUNICIPAL");
        printf("\n COMPLAINT MANAGEMENT SYSTEM");
        printf("\n========================================");

        printf("\n1. Register Public Complaint");
        printf("\n2. Display All Complaints");
        printf("\n3. Search Complaint by ID");
        printf("\n4. Add Municipal Vehicle");
        printf("\n5. Display Vehicle Details");
        printf("\n6. Create Waste Collection Schedule");
        printf("\n7. Assign Vehicle to Area");
        printf("\n8. Update Complaint Status");
        printf("\n9. Generate Area-wise Report");
        printf("\n10. Save Records");
        printf("\n11. Exit");

        printf("\n\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                registerComplaint();
                break;

            case 2:
                displayComplaints();
                break;

            case 3:
                searchComplaint();
                break;

            case 4:
                addVehicle();
                break;

            case 5:
                displayVehicles();
                break;

            case 6:
                addSchedule();
                break;

            case 7:
                assignVehicle();
                break;

            case 8:
                updateStatus();
                break;

            case 9:
                generateAreaReport();
                break;

            case 10:
                saveRecords();
                break;

            case 11:
                saveRecords();
                printf("\nThank you for using the system!\n");
                running = 0;
                break;

            default:
                printf("\nInvalid choice! Try again.\n");
        }
    }

    return 0;
}

