# Advanced SQL querying

This project involves exploring and analysing a Spotify dataset using SQL Server across three levels of complexity. The process began with exploratory data analysis to understand the dataset's structure, during which a data quality issue was identified and resolved by removing tracks with a zero duration.

Basic analysis followed, covering queries such as retrieving tracks with over 1 billion streams, listing albums and artists, filtering by licensed status and album type, and ranking artists by track count. A data type issue was encountered early on, as several numeric columns were stored as text, requiring type conversion throughout the project.

The intermediate analysis involved aggregations and comparisons, including average danceability per album, top energy tracks, official video performance, total views per album, and comparing which platform tracks were most played on.

The advanced section made use of window functions and CTEs. This included ranking the top 3 most-viewed tracks per artist using ROW_NUMBER(), filtering tracks above average liveness, calculating energy range per album with a WITH clause, filtering by energy-to-liveness ratio, and computing a cumulative sum of likes ordered by views. The final query required additional troubleshooting, as the likes and views columns contained decimal-formatted strings (e.g. 6220896.0) that could not be cast directly to BIGINT, and had to be routed through FLOAT first using TRY_CAST.
