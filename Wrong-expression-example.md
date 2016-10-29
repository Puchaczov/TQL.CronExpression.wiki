When provided expression is wrong, you won't receive evaluator object. For example, for expression **0,101 15,MON 10, ? * 26L 2015-20201**, you can expect errors like:

1. Value 101 cannot be used in segment Seconds. Value must be ranged from 0 - 59. **[Seconds]**
2. Unsupported field value 'MON' of type Name. This field can contains only values of types Integer,Star,Comma,Range. **[Minutes]**
3. Expression contains missing value. Missing nodes are placed in segment Hours. **[Hours]**
4. Value 26 cannot be used in segment DayOfWeek. Value must be ranged from 2 - 7. **[DayOfWeek]**
5. Value 20201 cannot be used in segment Year. Value must be ranged from 1970 - 3000. **[Year]**