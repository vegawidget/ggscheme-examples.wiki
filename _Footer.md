### Name of fields
*05/18/2019    wenyu* 

When I use the dataset `dataSets/landdata-states.csv`. I find vega-lite cannot recognize the field `Home.Value`. Well, I realized that Vega cannot recognize any name with a **dot(.)**.  For now, I don't find a way to let vega recognize a name contains a dot. And we know that R and ggplot2 can use dot in their name. If we cannot find a way to let vega understand dot, maybe we should change the column names of the dataset. For example, I use `Home_Value` rather than `Home.Value` to pass the test.