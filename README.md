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
