
## Question 1  :  Question 1. What is the start date and end date of the dataset?

 *  2009-01-01 to 2009-01-31
 *  2009-06-01 to 2009-07-01
 *  2024-01-01 to 2024-02-01
 *  2024-06-01 to 2024-07-01

Answer :  2009-06-01 to 2009-07-01

<img width="1128" height="612" alt="image" src="https://github.com/user-attachments/assets/e9b01cb0-7591-4dfc-984f-b2feb2118bc6" />

To answer this question, I ran the following SQL query code on the DLT dashboard.

```
SELECT 
    MIN(DATE(trip_pickup_date_time))  AS min_start_date,
    MAX(DATE(trip_dropoff_date_time)) AS max_end_date
FROM "nyc_taxi_trips"
```
---




## Question 2: What proportion of trips are paid with credit card?

 * 16.66%
 * 26.66%
 * 36.66%
 * 46.66%

   Answer : 26.66%

 I ran the following code, which multiplies the number of records with payment type credit by 100 and divides it by the total number of records. 

``` 
SELECT 
    ROUND(
        100.0 * SUM(
            CASE 
                WHEN LOWER(payment_type) = 'credit' THEN 1 
                ELSE 0 
            END
        ) / COUNT(*),
    2) AS credit_card_percentage
FROM "nyc_taxi_trips"
```

 <img width="1340" height="569" alt="image" src="https://github.com/user-attachments/assets/08a307a3-146f-49ff-af35-6b2932842e8d" />
 
 ---

## Question 3: What is the total amount of money generated in tips?
*  $4,063.41
*  $6,063.41
*  $8,063.41
*  $10,063.41

Answer : $6,063.41

To solve this problem, I identified the relevant tip column, and since this column named `tip_amt` might be null, I ran the following code: Code:

```
SELECT 
    ROUND(SUM(COALESCE(tip_amt, 0)), 2) AS total_tips
FROM "nyc_taxi_trips"
```

The result was 6.063,41

<img width="1163" height="457" alt="image" src="https://github.com/user-attachments/assets/28062f24-ead3-47f3-bac7-fb422a6be449" />

