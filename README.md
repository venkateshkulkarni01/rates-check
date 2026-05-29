I have one usecase to implement the reabte calcualtion for accounts for the trade date  .

below is the flow , i have provided date for example , all below time is US EST time.

T date : 28/05/2026   Trade date == >27/05/2026 (Working day US)

Step 1: T date (28/05/2026) 2 PM : Call OBFR API==> Get rates for T-1 date (27/05/2026) (Working day US)

Step 2: T date (28/05/2026) 11:30PM : Call PBAS Ingest ==> Positions for T-1 date (27/05/2026) 

--------Mid Night ----------------------------------------------
Step 3: T+1 date (29/05/2026) 12:30 AM : Call GPE status API ==> rates ready check for T date (28/05/2026) 

Once GPE rates are ready for T date call below API 
Step 4: T+1 date (29/05/2026) 12:45 AM: Call GPE Rates API ==> Get rates for T date (28/05/2026) 

Step 5 :  T+1 date (29/05/2026) 01:00 AM:   calculate and save Rebate rates for Trade date == >27/05/2026 


GPE rates availabe from Tuesday to Saturday .

Till Step 1 and Step 2   , am clear with impelemtation .

please suggest date identification from Step 3 onwords and further flow.

provide complete flow diagram ,and suggest all psossible scenario 

Your Step 1 and Step 2 are straightforward because both are tied to Trade Date (T-1).

The real complexity starts after midnight because:

GPE publishes rates for Business Date = T
But rebate calculation is for Trade Date = T-1
GPE availability is only Tuesday → Saturday
US business calendar + weekend handling becomes critical

The cleanest solution is:

Separate all dates into explicit business concepts instead of relying on "today/yesterday".

1. Recommended Date Model

Use these date variables everywhere in code.

Variable	Meaning	Example
systemDate	Current EST calendar date/time	29-May-2026 00:30
tradeDate	Date for which rebate is calculated	27-May-2026
obfrDate	OBFR rate date	27-May-2026
positionDate	PBAS position date	27-May-2026
gpeBusinessDate	GPE rate business date	28-May-2026
calcDate	Actual execution date	29-May-2026
2. Actual Business Logic

Your rebate calculation depends on:

Trade Date Positions  (T-1)
+
OBFR rates for T-1
+
GPE rates for T
=
Rebate calculation for T-1

That means:

Component	Date Used
Positions	T-1
OBFR	T-1
GPE	T
Final rebate output	T-1
3. Correct Timeline
Example Flow

Trade Date = 27-May-2026

Day T = 28-May-2026
Step 1 — 2:00 PM EST

Call OBFR API

Fetch:

OBFR rates for 27-May-2026

Save as:

obfrDate = previous US business day
Step 2 — 11:30 PM EST

Call PBAS ingest

Fetch:

Positions for 27-May-2026

Save:

positionDate = previous US business day
Midnight Boundary
Day T+1 = 29-May-2026
Step 3 — 12:30 AM EST

Call GPE Status API

Check readiness for:

gpeBusinessDate = 28-May-2026

NOT for trade date.

This is the most important distinction.

Step 4 — 12:45 AM EST

If ready:

Call GPE Rates API

Fetch:

GPE rates for 28-May-2026
Step 5 — 01:00 AM EST

Run rebate calculation for:

tradeDate = 27-May-2026

Using:

positions(27-May)
+ obfr(27-May)
+ gpe(28-May)
4. Core Rule (VERY IMPORTANT)

After midnight:

GPE date = current US business date
Trade date = previous US business date
5. Recommended Date Identification Logic
Core Utility Functions

You MUST implement:

LocalDate getPreviousBusinessDay(LocalDate date)
boolean isUSBusinessDay(LocalDate date)
LocalDate getNextBusinessDay(LocalDate date)

Use:

US Federal Holiday calendar
Weekend logic
6. Main Date Resolution Logic
During T day (before midnight)

Example:

28-May-2026

Resolve:

tradeDate = previousBusinessDay(systemDate)

Result:

tradeDate = 27-May-2026
After midnight (T+1)

Example:

29-May-2026 00:30

Resolve:

gpeBusinessDate = previousBusinessDay(systemDate)
tradeDate = previousBusinessDay(gpeBusinessDate)

Result:

gpeBusinessDate = 28-May-2026
tradeDate = 27-May-2026

This is the safest logic.

7. Production Flow Diagram
                +-----------------------+
                |  T Day 2:00 PM EST   |
                |  Call OBFR API       |
                +-----------+-----------+
                            |
                            v
               Fetch OBFR for T-1
                            |
                            v

                +-----------------------+
                | T Day 11:30 PM EST   |
                | PBAS Position Ingest |
                +-----------+-----------+
                            |
                            v
             Fetch Positions for T-1
                            |
                            |
---------------------- MIDNIGHT ----------------------

                            |
                            v

                +-----------------------+
                | T+1 Day 12:30 AM EST |
                | GPE Status Check     |
                +-----------+-----------+
                            |
                            v
               Check GPE Ready for T
                            |
                    +-------+------+
                    |              |
                  READY          NOT READY
                    |              |
                    v              v

        +------------------+    Retry
        | Call GPE Rates   |
        | Fetch rates T    |
        +--------+---------+
                 |
                 v

       +----------------------+
       | Rebate Calculation   |
       | For Trade Date T-1   |
       +----------+-----------+
                  |
                  v

      positions(T-1)
      + obfr(T-1)
      + gpe(T)

                  |
                  v

        Save rebate for T-1
8. CRITICAL Weekend Scenarios
Scenario 1 — Monday Processing
Monday 01-Jun-2026
Item	Value
Trade Date	Friday 29-May
OBFR	Friday 29-May
Positions	Friday 29-May
GPE Date	Monday 01-Jun

This is VALID if GPE publishes Monday rates Tuesday early morning.

Scenario 2 — Saturday

GPE available Saturday.

Example:

Saturday 30-May 00:30

GPE business date:

Friday 29-May

Trade date:

Thursday 28-May
Scenario 3 — Sunday

NO GPE publishing.

You should:

Skip flow
OR
Wait until Monday night cycle
Scenario 4 — US Holiday

Example:

Monday holiday
Tuesday processing

Then:

Value	Result
Previous business day	Friday
GPE business date	Tuesday
Trade date	Friday

Always use business calendar.

9. Recommended Retry Strategy

GPE readiness may be delayed.

Recommended:

12:30 AM → Check
12:40 AM → Retry
12:50 AM → Retry
01:00 AM → Retry
01:10 AM → Alert

Max retry window:

2 hours
10. Recommended State Machine

This avoids duplicate calculations.

State	Meaning
OBFR_COMPLETED	Step 1 done
PBAS_COMPLETED	Step 2 done
GPE_WAITING	Waiting for rates
GPE_READY	Status API success
GPE_FETCHED	Rates downloaded
REBATE_CALCULATED	Completed
FAILED	Error
11. Best Architecture Recommendation

Do NOT calculate dates dynamically in every job.

Instead create a:

Business Context Object

Example:

{
  "systemDateTime": "2026-05-29T00:30:00",
  "tradeDate": "2026-05-27",
  "gpeBusinessDate": "2026-05-28",
  "obfrDate": "2026-05-27",
  "positionDate": "2026-05-27"
}

Pass this object through all services.

This removes 90% of production bugs.

12. Most Important Production Risks
A. Midnight Date Bug

Very common mistake:

LocalDate.now()

after midnight changes everything.

Always derive dates from:

businessDateContext

NOT current runtime date.

B. Timezone Bug

Always use:

America/New_York

Never server timezone.

C. Weekend/Holiday Bug

Never use:

minusDays(1)

Always:

previousBusinessDay()
13. Final Recommended Formula
Universal Rule
tradeDate = previousBusinessDay(gpeBusinessDate)

gpeBusinessDate = previousBusinessDay(currentDateAfterMidnight)

This rule works for:

weekdays
weekends
holidays
year-end
month-end
14. Suggested Scheduler Design
Job	Time EST
OBFR Fetch	2:00 PM
PBAS Ingest	11:30 PM
GPE Poller	Every 10 min from 12:30 AM
Rebate Calc	Immediately after GPE ready
15. Recommended Enhancement

Maintain a control table:

Trade Date	OBFR	PBAS	GPE	Calc
2026-05-27	Y	Y	Y	Y

This helps:

reruns
recovery
reconciliation
audit
backfills
Please create complete flow diagram with all critical senarios  for  1. Monday ,2. Satruday ,3. Previous day as Holiday and 4. Normal day  with timing , so that it will be easy to understand and implement 
Rebate Calculation — Complete Operational Flow
Core Business Rule
Rebate Calculation Trade Date = Previous US Business Day of GPE Business Date

OR

tradeDate = previousBusinessDay(gpeBusinessDate)
Master Processing Timeline
Step	EST Time	Process	Date Used
Step 1	T Day 2:00 PM	OBFR API	T-1
Step 2	T Day 11:30 PM	PBAS Positions	T-1
Step 3	T+1 Day 12:30 AM	GPE Status Check	T
Step 4	T+1 Day 12:45 AM	GPE Rates Fetch	T
Step 5	T+1 Day 01:00 AM	Rebate Calculation	Trade Date = T-1
IMPORTANT DATE RELATION
Data	Date
Positions	Trade Date
OBFR	Trade Date
GPE Rates	Next Business Day
Final Rebate Save	Trade Date
1. NORMAL DAY FLOW
Example
Item	Value
Current Day	Thursday 28-May-2026
Previous Business Day	Wednesday 27-May-2026
Normal Day Timeline
==================================================================================
NORMAL WEEKDAY FLOW
==================================================================================

Trade Date               : 27-May-2026 (Wednesday)
GPE Business Date        : 28-May-2026 (Thursday)

==================================================================================

28-May-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for 27-May-2026

Save:
    obfrDate = 27-May-2026

==================================================================================

28-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for 27-May-2026

Save:
    positionDate = 27-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

29-May-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE rates ready for 28-May-2026

IF READY:
    Continue

ELSE:
    Retry every 10 mins

==================================================================================

29-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 28-May-2026

Save:
    gpeBusinessDate = 28-May-2026

==================================================================================

29-May-2026 01:00 AM EST
------------------------
Run Rebate Calculation

Using:
    Positions      -> 27-May-2026
    OBFR Rates     -> 27-May-2026
    GPE Rates      -> 28-May-2026

Calculate:
    Rebate for Trade Date 27-May-2026

Save:
    rebate_trade_date = 27-May-2026

==================================================================================
2. MONDAY FLOW
CRITICAL SCENARIO

Monday processing is special because previous business day is Friday.

Example
Item	Value
Current Day	Monday 01-Jun-2026
Previous Business Day	Friday 29-May-2026
Monday Timeline
==================================================================================
MONDAY FLOW
==================================================================================

Trade Date               : 29-May-2026 (Friday)
Weekend                  : Saturday + Sunday skipped
GPE Business Date        : 01-Jun-2026 (Monday)

==================================================================================

01-Jun-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for 29-May-2026 (Friday)

==================================================================================

01-Jun-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for 29-May-2026 (Friday)

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

02-Jun-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for 01-Jun-2026 (Monday)

==================================================================================

02-Jun-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 01-Jun-2026

==================================================================================

02-Jun-2026 01:00 AM EST
------------------------
Run Rebate Calculation

Using:
    Positions      -> Friday 29-May-2026
    OBFR Rates     -> Friday 29-May-2026
    GPE Rates      -> Monday 01-Jun-2026

Calculate:
    Rebate for Friday 29-May-2026

==================================================================================
Monday Critical Logic
Current Date             = Monday
Trade Date               = Previous Business Day = Friday
GPE Business Date        = Monday
3. SATURDAY FLOW
IMPORTANT

GPE rates are available Tuesday → Saturday.

Saturday early morning processing corresponds to Friday business date.

Example
Item	Value
Current Runtime	Saturday 30-May-2026 12:30 AM
GPE Business Date	Friday 29-May-2026
Trade Date	Thursday 28-May-2026
Saturday Timeline
==================================================================================
SATURDAY FLOW
==================================================================================

Trade Date               : 28-May-2026 (Thursday)
GPE Business Date        : 29-May-2026 (Friday)

==================================================================================

29-May-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for 28-May-2026

==================================================================================

29-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for 28-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

30-May-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for 29-May-2026

==================================================================================

30-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 29-May-2026

==================================================================================

30-May-2026 01:00 AM EST
------------------------
Run Rebate Calculation

Using:
    Positions      -> 28-May-2026
    OBFR Rates     -> 28-May-2026
    GPE Rates      -> 29-May-2026

Calculate:
    Rebate for 28-May-2026

==================================================================================
Saturday Important Note
Saturday 12:30 AM processing still belongs to Friday business cycle.
4. PREVIOUS DAY HOLIDAY FLOW
Example Scenario

Monday is US Holiday.

Item	Value
Holiday	Monday 25-May-2026
Processing Day	Tuesday 26-May-2026
Previous Business Day	Friday 22-May-2026
Holiday Timeline
==================================================================================
PREVIOUS BUSINESS DAY HOLIDAY FLOW
==================================================================================

Holiday                  : Monday 25-May-2026
Trade Date               : Friday 22-May-2026
GPE Business Date        : Tuesday 26-May-2026

==================================================================================

26-May-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for Friday 22-May-2026

==================================================================================

26-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for Friday 22-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

27-May-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for Tuesday 26-May-2026

==================================================================================

27-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for Tuesday 26-May-2026

==================================================================================

27-May-2026 01:00 AM EST
------------------------
Run Rebate Calculation

Using:
    Positions      -> Friday 22-May-2026
    OBFR Rates     -> Friday 22-May-2026
    GPE Rates      -> Tuesday 26-May-2026

Calculate:
    Rebate for Friday 22-May-2026

==================================================================================
Holiday Critical Logic
If previous day is holiday:

tradeDate = previousBusinessDay(currentBusinessDate)

NOT currentDate - 1
MASTER DATE IDENTIFICATION LOGIC
BEFORE MIDNIGHT (OBFR + PBAS)
LocalDate businessDate = currentUSDate;

LocalDate tradeDate =
    previousBusinessDay(businessDate);
AFTER MIDNIGHT (GPE FLOW)
LocalDate calcDate = currentUSDate;

LocalDate gpeBusinessDate =
    previousBusinessDay(calcDate);

LocalDate tradeDate =
    previousBusinessDay(gpeBusinessDate);
UNIVERSAL DATE MAPPING TABLE
Runtime Day	Runtime Time	GPE Business Date	Trade Date
Tuesday 12:30 AM	After Midnight	Monday	Friday/Previous Business Day
Wednesday 12:30 AM	After Midnight	Tuesday	Monday
Thursday 12:30 AM	After Midnight	Wednesday	Tuesday
Friday 12:30 AM	After Midnight	Thursday	Wednesday
Saturday 12:30 AM	After Midnight	Friday	Thursday
Sunday	No Processing	No GPE	No Calc
Monday 12:30 AM	Usually No GPE	Skip	Skip
RETRY FLOW FOR GPE
==================================================================================
GPE RETRY FLOW
==================================================================================

12:30 AM -> Status Check
12:40 AM -> Retry
12:50 AM -> Retry
01:00 AM -> Retry
01:10 AM -> Retry
01:20 AM -> Alert Support Team
02:00 AM -> Mark FAILED

==================================================================================
COMPLETE PRODUCTION FLOW
==================================================================================
                    COMPLETE REBATE PROCESS FLOW
==================================================================================

                    +----------------------+
                    | Start Daily Process  |
                    +----------+-----------+
                               |
                               v

               +-------------------------------+
               | Resolve Business Dates        |
               |                               |
               | tradeDate                     |
               | gpeBusinessDate               |
               | obfrDate                      |
               | positionDate                  |
               +---------------+---------------+
                               |
                               v

               +-------------------------------+
               | 2:00 PM EST                   |
               | Call OBFR API                 |
               +---------------+---------------+
                               |
                               v

               Fetch OBFR Rates for tradeDate
                               |
                               v

               +-------------------------------+
               | 11:30 PM EST                  |
               | PBAS Position Ingest          |
               +---------------+---------------+
                               |
                               v

               Fetch Positions for tradeDate
                               |
============================ MIDNIGHT ============================================

                               |
                               v

               +-------------------------------+
               | 12:30 AM EST                  |
               | Call GPE Status API           |
               +---------------+---------------+
                               |
                    +----------+----------+
                    |                     |
                 READY               NOT READY
                    |                     |
                    v                     v
      +-----------------------+      Retry Loop
      | Fetch GPE Rates       |
      | for gpeBusinessDate   |
      +-----------+-----------+
                  |
                  v

      +-----------------------------------+
      | Rebate Calculation                |
      |                                   |
      | positions(tradeDate)              |
      | + obfr(tradeDate)                 |
      | + gpe(gpeBusinessDate)            |
      +----------------+------------------+
                       |
                       v

            Save rebate for tradeDate
                       |
                       v

               +----------------+
               | Process END    |
               +----------------+

==================================================================================
MOST IMPORTANT IMPLEMENTATION RULES
NEVER USE
LocalDate.now().minusDays(1)
ALWAYS USE
previousBusinessDay()
ALWAYS USE TIMEZONE
America/New_York
ALWAYS STORE
Field	Required
trade_date	YES
gpe_business_date	YES
calc_timestamp	YES
timezone	YES
FINAL RECOMMENDED FORMULA
gpeBusinessDate =
    previousBusinessDay(currentDateAfterMidnight);

tradeDate =
    previousBusinessDay(gpeBusinessDate);

This single rule handles:

normal days
Monday
Saturday
holidays
year-end
month-end
long weekends
DST changes
reruns
backfills
Please provide logic for previousBusinessDay()

previousBusinessDay() is the most critical function in your entire flow.

It must correctly handle:

Weekends
US holidays
Long weekends
Year-end transitions
Month-end transitions
1. Expected Behavior
Input Date	previousBusinessDay() Result
Tue 26-May-2026	Fri 22-May-2026 (Monday holiday)
Mon 01-Jun-2026	Fri 29-May-2026
Sun 31-May-2026	Fri 29-May-2026
Sat 30-May-2026	Fri 29-May-2026
Thu 28-May-2026	Wed 27-May-2026
Fri 01-Jan-2027 (Holiday)	Thu 31-Dec-2026
2. Core Algorithm
Loop backwards one day at a time
until:
    date is NOT weekend
    AND
    date is NOT US holiday
3. Recommended Java Implementation
Java 17+ Example
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Set;

public class BusinessDateUtil {

    // Example holiday set
    // Ideally load from DB/API/config file
    private static final Set<LocalDate> US_HOLIDAYS = Set.of(
            LocalDate.of(2026, 1, 1),   // New Year
            LocalDate.of(2026, 5, 25),  // Memorial Day
            LocalDate.of(2026, 7, 4),   // Independence Day
            LocalDate.of(2026, 9, 7),   // Labor Day
            LocalDate.of(2026, 11, 26), // Thanksgiving
            LocalDate.of(2026, 12, 25)  // Christmas
    );

    public static LocalDate previousBusinessDay(LocalDate date) {

        LocalDate previousDate = date.minusDays(1);

        while (isWeekend(previousDate)
                || isUSHoliday(previousDate)) {

            previousDate = previousDate.minusDays(1);
        }

        return previousDate;
    }

    private static boolean isWeekend(LocalDate date) {

        DayOfWeek day = date.getDayOfWeek();

        return day == DayOfWeek.SATURDAY
                || day == DayOfWeek.SUNDAY;
    }

    private static boolean isUSHoliday(LocalDate date) {

        return US_HOLIDAYS.contains(date);
    }
}
4. Example Walkthroughs
Scenario 1 — Monday

Input:

01-Jun-2026 (Monday)

Flow:

minus 1 day -> Sunday -> weekend -> skip
minus 1 day -> Saturday -> weekend -> skip
minus 1 day -> Friday -> valid

Result:

29-May-2026
Scenario 2 — Tuesday After Monday Holiday

Input:

26-May-2026 (Tuesday)

Monday 25-May is holiday.

Flow:

minus 1 day -> Monday holiday -> skip
minus 1 day -> Sunday -> skip
minus 1 day -> Saturday -> skip
minus 1 day -> Friday -> valid

Result:

22-May-2026
Scenario 3 — Saturday

Input:

30-May-2026

Flow:

minus 1 day -> Friday -> valid

Result:

29-May-2026
5. Recommended Enterprise Version

In production systems:

DO NOT hardcode holidays.

Use:

DB table
holiday service
market calendar service
Recommended Holiday Table
holiday_date	country	description
2026-05-25	US	Memorial Day
2026-07-04	US	Independence Day
Production Version
public LocalDate previousBusinessDay(
        LocalDate inputDate,
        Set<LocalDate> holidays) {

    LocalDate date = inputDate.minusDays(1);

    while (true) {

        boolean weekend =
                date.getDayOfWeek() == DayOfWeek.SATURDAY
             || date.getDayOfWeek() == DayOfWeek.SUNDAY;

        boolean holiday =
                holidays.contains(date);

        if (!weekend && !holiday) {
            return date;
        }

        date = date.minusDays(1);
    }
}
6. IMPORTANT EDGE CASES
A. Long Weekend

Example:

Monday holiday

Function automatically skips:

Monday holiday
Sunday
Saturday

Returns Friday.

B. Consecutive Holidays

Example:

Thursday holiday
Friday holiday

Function skips both.

C. Year Boundary

Input:

01-Jan-2027

Correctly returns:

31-Dec-2026
7. CRITICAL DESIGN RULE

Never do this:

date.minusDays(1)

This breaks:

Monday
Holidays
Long weekends
8. Recommended Additional Functions

You will likely also need:

nextBusinessDay()
public LocalDate nextBusinessDay(
        LocalDate inputDate,
        Set<LocalDate> holidays) {

    LocalDate date = inputDate.plusDays(1);

    while (true) {

        boolean weekend =
                date.getDayOfWeek() == DayOfWeek.SATURDAY
             || date.getDayOfWeek() == DayOfWeek.SUNDAY;

        boolean holiday =
                holidays.contains(date);

        if (!weekend && !holiday) {
            return date;
        }

        date = date.plusDays(1);
    }
}
isBusinessDay()
public boolean isBusinessDay(
        LocalDate date,
        Set<LocalDate> holidays) {

    boolean weekend =
            date.getDayOfWeek() == DayOfWeek.SATURDAY
         || date.getDayOfWeek() == DayOfWeek.SUNDAY;

    boolean holiday =
            holidays.contains(date);

    return !weekend && !holiday;
}
9. Recommended Usage in Your Flow
Before Midnight
LocalDate businessDate = currentESTDate;

LocalDate tradeDate =
        previousBusinessDay(businessDate, holidays);
After Midnight
LocalDate calcDate = currentESTDate;

LocalDate gpeBusinessDate =
        previousBusinessDay(calcDate, holidays);

LocalDate tradeDate =
        previousBusinessDay(gpeBusinessDate, holidays);
10. BEST PRACTICE (VERY IMPORTANT)

Always log:

currentDate
tradeDate
gpeBusinessDate
timezone
holidaySkipped
weekendSkipped

This saves massive debugging effort in production.



** Calculation — Complete Operational Flow**
Core Business Rule
RB Calculation Trade Date = Previous US Business Day of GPE Business Date
OR
tradeDate = previousBusinessDay(gpeBusinessDate)

**Master Processing Timeline**
Step	  EST Time	        Process	          Date Used
Step 1	T Day 2:00 PM	    OB  API	          T-1
Step 2	T Day 11:30 PM	   Positions    	  T-1
Step 3	T+1 Day 12:30 AM	GPE Status Check	T
Step 4	T+1 Day 12:45 AM	GPE Rates Fetch	  T
Step 5	T+1 Day 01:00 AM	Re  cal         	Trade Date = T-1


**IMPORTANT DATE RELATION**
Data	                Date
Positions	            Trade Date
OB  	                Trade Date
GPE Rates	            Next Business Day
Final RB Save	    Trade Date


**1. NORMAL DAY FLOW**
Example
Item	                      Value
Current Day	                Thursday 28-May-2026
Previous Business Day	      Wednesday 27-May-2026

**Normal Day Timeline**
==================================================================================
NORMAL WEEKDAY FLOW
==================================================================================
Trade Date               : 27-May-2026 (Wednesday)
GPE Business Date        : 28-May-2026 (Thursday)

==================================================================================

28-May-2026 02:00 PM EST
------------------------
Call OBFR API
Fetch:
    OBFR Rates for 27-May-2026
Save:
    obfrDate = 27-May-2026

==================================================================================

28-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest
Fetch:
    Positions for 27-May-2026
Save:
    positionDate = 27-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

29-May-2026 12:30 AM EST
------------------------
Call GPE Status API
Check:
    GPE rates ready for 28-May-2026
IF READY:
    Continue
ELSE:
    Retry every 10 mins

==================================================================================

29-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 28-May-2026
Save:
    gpeBusinessDate = 28-May-2026

==================================================================================

29-May-2026 01:00 AM EST
------------------------
Run RB Calculation
Using:
    Positions      -> 27-May-2026
    OBFR Rates     -> 27-May-2026
    GPE Rates      -> 28-May-2026
Calculate:
    RB for Trade Date 27-May-2026
Save:
    RB_trade_date = 27-May-2026

==================================================================================


**2. MONDAY FLOW** 
**CRITICAL SCENARIO**
Monday processing is special because previous business day is Friday.

Example
Item	                      Value
Current Day	              Monday 01-Jun-2026
Previous Business Day	    Friday 29-May-2026

**Monday Timeline**

==================================================================================
MONDAY FLOW
==================================================================================

Trade Date               : 29-May-2026 (Friday)
Weekend                  : Saturday + Sunday skipped
GPE Business Date        : 01-Jun-2026 (Monday)

==================================================================================

01-Jun-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for 29-May-2026 (Friday)

==================================================================================

01-Jun-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for 29-May-2026 (Friday)

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

02-Jun-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for 01-Jun-2026 (Monday)

==================================================================================

02-Jun-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 01-Jun-2026

==================================================================================

02-Jun-2026 01:00 AM EST
------------------------
Run RB Calculation

Using:
    Positions      -> Friday 29-May-2026
    OBFR Rates     -> Friday 29-May-2026
    GPE Rates      -> Monday 01-Jun-2026

Calculate:
    RB for Friday 29-May-2026

==================================================================================

**Monday Critical Logic**

Current Date             = Monday
Trade Date               = Previous Business Day = Friday
GPE Business Date        = Monday

**3. SATURDAY FLOW**
IMPORTANT
GPE rates are available Tuesday → Saturday.
Saturday early morning processing corresponds to Friday business date.

Example
Item	Value
Current Runtime	Saturday 30-May-2026 12:30 AM
GPE Business Date	Friday 29-May-2026
Trade Date	Thursday 28-May-2026

**Saturday Timeline**

==================================================================================
SATURDAY FLOW
==================================================================================

Trade Date               : 28-May-2026 (Thursday)
GPE Business Date        : 29-May-2026 (Friday)

==================================================================================

29-May-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for 28-May-2026

==================================================================================

29-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for 28-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

30-May-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for 29-May-2026

==================================================================================

30-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for 29-May-2026

==================================================================================

30-May-2026 01:00 AM EST
------------------------
Run RB Calculation

Using:
    Positions      -> 28-May-2026
    OBFR Rates     -> 28-May-2026
    GPE Rates      -> 29-May-2026

Calculate:
    RB for 28-May-2026

==================================================================================

**Saturday Important Note**

Saturday 12:30 AM processing still belongs to Friday business cycle.

**4. PREVIOUS DAY HOLIDAY FLOW**
Example Scenario

Monday is US Holiday.

Item	                      Value
Holiday	                   Monday  25-May-2026
Processing Day	           Tuesday 26-May-2026
Previous Business Day	     Friday 22-May-2026


**Holiday Timeline**

==================================================================================
PREVIOUS BUSINESS DAY HOLIDAY FLOW
==================================================================================

Holiday                  : Monday 25-May-2026
Trade Date               : Friday 22-May-2026
GPE Business Date        : Tuesday 26-May-2026

==================================================================================

26-May-2026 02:00 PM EST
------------------------
Call OBFR API

Fetch:
    OBFR Rates for Friday 22-May-2026

==================================================================================

26-May-2026 11:30 PM EST
------------------------
Call PBAS Position Ingest

Fetch:
    Positions for Friday 22-May-2026

==================================================================================
----------------------------- MIDNIGHT -------------------------------------------
==================================================================================

27-May-2026 12:30 AM EST
------------------------
Call GPE Status API

Check:
    GPE Rates Ready for Tuesday 26-May-2026

==================================================================================

27-May-2026 12:45 AM EST
------------------------
Call GPE Rates API

Fetch:
    GPE Rates for Tuesday 26-May-2026

==================================================================================

27-May-2026 01:00 AM EST
------------------------
Run RB Calculation

Using:
    Positions      -> Friday 22-May-2026
    OBFR Rates     -> Friday 22-May-2026
    GPE Rates      -> Tuesday 26-May-2026

Calculate:
    RB for Friday 22-May-2026

==================================================================================

**Holiday Critical Logic**

If previous day is holiday:
tradeDate = previousBusinessDay(currentBusinessDate)
NOT currentDate - 1


**UNIVERSAL DATE MAPPING TABLE**
Runtime Day	          Runtime Time	        GPE Business Date	      Trade Date
Tuesday 12:30 AM	    After Midnight	      Monday	                Friday/Previous Business Day
Wednesday 12:30 AM	  After Midnight	      Tuesday	                Monday
Thursday 12:30 AM	    After Midnight	      Wednesday	              Tuesday
Friday 12:30 AM	      After Midnight	      Thursday	              Wednesday
Saturday 12:30 AM	    After Midnight	      Friday	                Thursday
Sunday	              No Processing	        No GPE	                No Calc
Monday 12:30 AM	      Usually No GPE	      Skip	                  Skip

**RETRY FLOW FOR GPE**

==================================================================================
GPE RETRY FLOW
==================================================================================

12:30 AM -> Status Check
12:40 AM -> Retry
12:50 AM -> Retry
01:00 AM -> Retry
01:10 AM -> Retry
01:20 AM -> Alert Support Team
02:00 AM -> Mark FAILED

==================================================================================


**COMPLETE PRODUCTION FLOW**

==================================================================================
                    COMPLETE RB PROCESS FLOW
==================================================================================

                    +----------------------+
                    | Start Daily Process  |
                    +----------+-----------+
                               |
                               v

               +-------------------------------+
               | Resolve Business Dates        |
               |                               |
               | tradeDate                     |
               | gpeBusinessDate               |
               | obfrDate                      |
               | positionDate                  |
               +---------------+---------------+
                               |
                               v

               +-------------------------------+
               | 2:00 PM EST                   |
               | Call OBFR API                 |
               +---------------+---------------+
                               |
                               v

               Fetch OBFR Rates for tradeDate
                               |
                               v

               +-------------------------------+
               | 11:30 PM EST                  |
               | PBAS Position Ingest          |
               +---------------+---------------+
                               |
                               v

               Fetch Positions for tradeDate
                               |
============================ MIDNIGHT ============================================

                               |
                               v

               +-------------------------------+
               | 12:30 AM EST                  |
               | Call GPE Status API           |
               +---------------+---------------+
                               |
                    +----------+----------+
                    |                     |
                 READY               NOT READY
                    |                     |
                    v                     v
      +-----------------------+      Retry Loop
      | Fetch GPE Rates       |
      | for gpeBusinessDate   |
      +-----------+-----------+
                  |
                  v

      +-----------------------------------+
      | RB Calculation                |
      |                                   |
      | positions(tradeDate)              |
      | + obfr(tradeDate)                 |
      | + gpe(gpeBusinessDate)            |
      +----------------+------------------+
                       |
                       v

            Save RB for tradeDate
                       |
                       v

               +----------------+
               | Process END    |
               +----------------+

==================================================================================


MOST IMPORTANT IMPLEMENTATION RULES
NEVER USE

LocalDate.now().minusDays(1)

ALWAYS USE
previousBusinessDay()
ALWAYS USE TIMEZONE
America/New_York


**previousBusinessDay**

```java
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Set;

public class BusinessDateUtil {

    // Example holiday set
    // Ideally load from DB/API/config file
    private static final Set<LocalDate> US_HOLIDAYS = Set.of(
            LocalDate.of(2026, 1, 1),   // New Year
            LocalDate.of(2026, 5, 25),  // Memorial Day
            LocalDate.of(2026, 7, 4),   // Independence Day
            LocalDate.of(2026, 9, 7),   // Labor Day
            LocalDate.of(2026, 11, 26), // Thanksgiving
            LocalDate.of(2026, 12, 25)  // Christmas
    );

    public static LocalDate previousBusinessDay(LocalDate date) {

        LocalDate previousDate = date.minusDays(1);

        while (isWeekend(previousDate)
                || isUSHoliday(previousDate)) {

            previousDate = previousDate.minusDays(1);
        }

        return previousDate;
    }

    private static boolean isWeekend(LocalDate date) {

        DayOfWeek day = date.getDayOfWeek();

        return day == DayOfWeek.SATURDAY
                || day == DayOfWeek.SUNDAY;
    }

    private static boolean isUSHoliday(LocalDate date) {

        return US_HOLIDAYS.contains(date);
    }
}
```
