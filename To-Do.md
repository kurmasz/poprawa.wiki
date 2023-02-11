# Anna

* Move the "grade threshold" data to the config file.
  * Specifically, I put sample `progress_thresholds` data in `spec/data/testWorkbook_config.rb`.  
  * Grab the data from here in  `ReportGenerators#generate_mark_breakdown`.  I think it will be as easy as grabbing `category[:progress_thresholds]`.
  * If `category[:progress_thresholds]` is `nil`, then don't generate a graph.
  * (Notice that `m` is "meets_expectations", not "mastered")
* Come up with a name for your graph plug-in so that we can refer to it by name in the documentation.
* Finish the incomplete specs at the end of `workbook_builder/command_line_spec`

# Zack
* Set up with bundler
* Add a Proc option to workbook_builder's roster_config. (And test.)

# Anybody
* Add a `--force` option to workbook_builder that forces the overwriting of an output file without asking.
* If an output file is overwritten, copy the original to another file with `~` appended to the filename.


# Completed 