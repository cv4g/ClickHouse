clickhouse_add_executable(statistics_serialization statistics_serialization.cpp)
target_link_libraries(statistics_serialization PRIVATE
    ch_contrib::gbenchmark_all
    dbms)
