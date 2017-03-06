# Mini Dimension

Solution to isolate rapidly changing SCD2 attributes on a wide dimensions. 

Mini dimension is related to primary dimension through fact.

![Dimension](https://github.com/nkreimer/BI/blob/master/img/mini-dimension.jpg)

The Status and Income attribute in the dimension are causing the dimension to grow rapidly. Those attributes should be pulled into a mini dimension.

![Dimension](https://github.com/nkreimer/BI/blob/master/img/mini-dimension2.jpg)

Dimensions will then be related through the Fact table.

![Dimension](https://github.com/nkreimer/BI/blob/master/img/mini-dimension3.jpg)