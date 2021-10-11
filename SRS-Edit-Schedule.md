## Edit Schedule details


### Process

- *Admin*, *Secretary* have access to this component from ***List of Schedules***

- This feature allows editing schedule of a particular group

- Old instance of event occurrence is replaced with the new one (id is the same). Scheduled events are recreated accordingly. Any events with lessons attached are not removed

- After clicking on hover icon ***Edit*** - system will redirect the user to ***Schedules Tabs*** component with an active Tab *(tab color: blue)* ***Edit Schedule*** and relevant content

- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with current field values

-  While requests are pending, ***Loader*** is rendered

- ***Not Found*** component will be rendered if the schedule or group with current IDs doesn't exist


### Requirements for the Form

- User is able to edit all fields in the form excepting ***Group Name***

- There are *9* fields in the form with accordant validation in each of them:
  - ***Group Name*** field - edit is *disabled*

  - ***Theme*** select list allows to choose the *theme* name from the list, which displays available themes for each chosen group

  - ***Mentor*** select list allows to choose the event's mentor

  - ***Start Date/Time*** field allows changing event's starting date and time. 
    - Valid date in format DD.MM.YYYY is required

  - ***Finish Date/Time*** field allows changing event's finishing date and time
       - Valid date in format DD.MM.YYYY is required
       - Date value should be bigger than start date value

  - ***Periodicity*** select list allows to choose one of **4** types of recurrence pattern:

      1. *Daily* - causes an event to repeat based on a number of days between each occurrence.\
      (**Example:** *Repeat this event every three days*);

      2. *Weekly* - causes an event to repeat on the same day or days of the week, based on the number of weeks between each set of occurrences.\
      (**Example:** *Repeat this event every other Monday and Tuesday*);

      3. *AbsoluteMonthly* - causes an event to repeat on the same day of the month (for example, the 15th), based on the number of months between each occurrence.\
      (**Example:** *Repeat this event on the 15th of every month*);

       4. *RelativeMonthly* - causes an event to repeat on the same day of the week in the same relative position in the month, based on the number of months between each occurrence.\
       (**Example:** *Repeat this event every second Wednesday of the month*);

  - ***Interval*** field allows to choose the *Interval value* representing how often the event would occur.

    >Depending on the chosen type of recurrence pattern ( ***Periodicity*** field ) interval has the different designation and limit:
    > - for *Daily* type - Specifies the number of days between each occurrence\
    (min - 1 , max - 360);
    > - for *Weekly* type - Specifies the number of weeks between each set of occurrences\
    (min - 1 , max - 4);
    > - for *AbsoluteMonthly* type - Specifies the number of months between each occurrence\
    (min - 1 , max - 12);
    > - for *RelativeMonthly* type - Specifies the number of months between each occurrence\
    (min - 1 , max - 12);


  - ***Day of Week*** field allows changing list of week's days which specifies on which day(s) of the week the event can occur:
    - This field requires string in format *"Monday"* of the existing days of repeating;
    - User can choose a day from the list of tips
    - Click on Button "+" provokes adding day name to the list of days of week;
    - Click on the symbol "X" near the day's name provokes removing the day from the list of days of week; 

  - ***Index*** select list allows to choose value which represent the number of a week related to a month *(First, Second, Last, etc)* limited to 5 different options. Default  - *first*.

    >***Index*** select list is displayed only when chosen type of recurrence pattern ( ***Periodicity*** field ) is *Relative Monthly*.


![edit-schedule](https://user-images.githubusercontent.com/79538541/136741061-4b29f0b2-399d-4e3c-b3f5-222e66fa466f.jpg)

![edit-schedule-index](https://user-images.githubusercontent.com/79538541/136741064-db557897-e802-4e69-905e-513c352b905b.jpg)

![week-day](https://user-images.githubusercontent.com/79538541/136741065-d46b7fdd-b3cd-42cd-a2b9-76589ac4592b.jpg)

![week-day-error](https://user-images.githubusercontent.com/79538541/136741067-693038a5-3ed8-43c8-8114-92265dc944b7.jpg)


### General Requirements
- User must be logged in as *Secretary* or *Admin*

 - The Button *Arrow*, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(***List of Schedules***)

 - The ***Delete*** button is active. When the user makes changes in any field the *Delete* button is disabled

 - Clicking on the ***Delete*** button opens the modal window  with message *"Are you sure you want to exclude this schedule?"* and 2 active buttons ***Cancle*** and ***Delete***
 
 - The ***Clear*** button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the *Clear* button is active

 - The ***Save*** button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the *Save* button is active

 Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)