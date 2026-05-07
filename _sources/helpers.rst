Helpers
=======

Preparing data for dataframes
-----------------------------


The :func:`to_rows <lseg_analytics.pricing.helpers.to_rows>` function is used to prepare data for dataframes. It takes a list of models
and converts it to a dictionary that makes sense as a dataframe input parameter.

:func:`to_rows <lseg_analytics.pricing.helpers.to_rows>` is dataframe-library agnostic, you can use any libraries that support a list of dictionaries as input, such as
`pandas <https://pandas.pydata.org/>`_, `datatable <https://datatable.readthedocs.io/en/latest/index.html>`_ or `polars <https://pola.rs/>`_.

:func:`to_rows <lseg_analytics.pricing.helpers.to_rows>` is opinionated about what data should be included in the dataframe.

Example in pandas
^^^^^^^^^^^^^^^^^

>>> from pandas import DataFrame
>>> from lseg_analytics.pricing.market_data import fx_forward_curves
>>> curve = fx_forward_curves.load()
>>> result = curve.calculate()
>>> print(DataFrame(to_rows(result.curve.curve_points)))
  tenor  start_date    end_date  ...  outright.bid  outright.ask  outright.mid
0    1D  2021-01-01  2021-01-02  ...             3             4             5


Example in datatable
^^^^^^^^^^^^^^^^^^^^

>>> print(datatable.Frame(to_rows(curve_output.curve_points)))
   | tenor  start_date  end_date    swap_point.bid  swap_point.ask  swap_point.mid  outright.bid  outright.ask  outright.mid
   | str32  date32      date32                int8           int32           int32         int32         int32         int32
-- + -----  ----------  ----------  --------------  --------------  --------------  ------------  ------------  ------------
 0 | 1D     2021-01-01  2021-01-02               1               2               3             3             4             5
[1 row x 9 columns]


Example in polars
^^^^^^^^^^^^^^^^^

>>> print(polars.DataFrame(to_rows(curve_output.curve_points)))
┌───────┬────────────┬────────────┬────────────┬───┬───────────┬───────────┬───────────┬───────────┐
│ tenor ┆ start_date ┆ end_date   ┆ swap_point ┆ … ┆ swap_poin ┆ outright. ┆ outright. ┆ outright. │
│ ---   ┆ ---        ┆ ---        ┆ .bid       ┆   ┆ t.mid     ┆ bid       ┆ ask       ┆ mid       │
│ str   ┆ date       ┆ date       ┆ ---        ┆   ┆ ---       ┆ ---       ┆ ---       ┆ ---       │
│       ┆            ┆            ┆ i64        ┆   ┆ i64       ┆ i64       ┆ i64       ┆ i64       │
╞═══════╪════════════╪════════════╪════════════╪═══╪═══════════╪═══════════╪═══════════╪═══════════╡
│ 1D    ┆ 2021-01-01 ┆ 2021-01-02 ┆ 1          ┆ … ┆ 3         ┆ 3         ┆ 4         ┆ 5         │
└───────┴────────────┴────────────┴────────────┴───┴───────────┴───────────┴───────────┴───────────┘


