## update

```
# select * from local_outfit_house_skustyle where package_id=1869 and status=10;
update local_outfit_house_skustyle set studio_id=9 where package_id=1869 and status=10;
```

https://www.runoob.com/mysql/mysql-update-query.html

https://blog.csdn.net/sinat_30397435/article/details/52164127


## limit

```
SELECT expressions
FROM tables
[WHERE conditions]
[ORDER BY expression [ ASC | DESC ]]
LIMIT number_rows [ OFFSET offset_value ];
```

LIMIT number_rows

    It specifies a limited number of rows in the result set to be returned based on number_rows. For example, LIMIT 10 would return the first 10 rows matching the SELECT criteria. This is where sort order matters so be sure to use an ORDER BY clause appropriately.

https://www.techonthenet.com/sql/select_limit.php


## list 

```
select serialized_data from reversion_version where id in (2703190,2703287,2836041,2836042,2837586,2837587,2838622,2838627,2840987,2841031,2842451,2842640,2911299,2911349,2912167,2912168,2912984,2912985,2914105,2914144,2915769,2915770,2920625,2920626,2921594,2921595,2922152,2922252,2925535,2925537,2926623,2926627,2927455,2927456,2929152,2929153,2929737,2929788,3019839,3020341,3024974,3026389,3032818,3032825,3041708,3042326,3050386,3050535,3057669,3057706,3067512,3069029,3070930)
```

## string matching

`SELECT * FROM user WHERE login LIKE 'Test%';`

https://stackoverflow.com/questions/515039/use-or-like-to-compare-strings-in-sql

## date 

```sql
WHERE `create_time` BETWEEN "2020-06-10" AND "2020-06-12"
```

## count

`SELECT COUNT(*) FROM fitting_room1.body_measurement_userbodydetail`

