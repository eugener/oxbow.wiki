#### Overview

Starting with Java 6 any [JTable](http://docs.oracle.com/javase/6/docs/api/javax/swing/JTable.html) can be decorated with row filter UI based on [RowFilter](http://download.oracle.com/javase/6/docs/api/javax/swing/RowFilter.html).
All classes can be found in the `org.oxbow.swingbits.table.filter` package

Existing table can be decorated as:

```scala
JTable table = new JTable();
TableRowFilterSupport.forTable(table).apply();
```

or it can be done in one line together with JTable creation:

```scala
JTable table = TableRowFilterSupport
                  .forTable(new JTable())
                  .apply();
```

The table will aquire Excel-like filtering UI such as:

![](http://mcoj.files.wordpress.com/2011/02/swing-bits-table-filter.png)

Search in column popup can be enabled also:

```scala
JTable table = TableRowFilterSupport
                  .forTable(new JTable())
                  .searchable(true)
                  .apply();
```
![](http://posterous.com/getfile/files.posterous.com/temp-2011-02-12/urHfxFcCauFwsagsnuHbHnpudGyvmCHFeIdHmCjqxjhaHekzGmuBasHuuDwk/table-filter.png.scaled1000.png)

If default search using `toString` method is not satisfactory then custom 'object to string' translator can be added.

#### Custom Table Filter Implementations

In certain cases (like older versions of JXTable from SwingX library) default `RowFilter` based filtering will not work. This can be solved by custom implementation of `ITableFilter`. Such an implementation is shown [[here|JXTable-Filter-Implementation]]. In this case the signature of using `TableRowFilterSupport` will look slightly different:

```scala
JTable table = TableRowFilterSupport
                  .forFilter(new JXTableFilter(new JXTable()))
                  .searchable(true)
                  .apply();
```

#### Check List actions
Since version 0.0.3 check list shows actions on top of check items by default. Currently only one action ("(All)" is available with the plan to add more standard ones and provide the ability to create custom ones. 

![](http://posterous.com/getfile/files.posterous.com/temp-2011-02-14/qyHFuvhhnBouGlzeaJvnpbwGdFAcvudGgszbofAElhpFxoyrxkGJHBFaDdti/TableFilter_Actions.png)

It is possible to hide the actions:

```scala
JTable table = TableRowFilterSupport
                  .forTable(new JTable())
                  .searchable(true)
                  .actions(false)
                  .apply();
```