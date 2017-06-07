# Project Overview

The following diagram explores the structure of the project and their individual functions.

    data
        dinsafe.csv: most recent database csv
    io
        export.sh: exporting database to MogoDB
        import.sh: importing database from the city
    literals
        format.txt: specifies the format of the xml city data
        source.txt: provides url for city data
        destination.txt**: contains database credentials
    test
        run_tests: unit testing driver, runs tests
        test_analysis*: specifies test cases to check
    transform
        analysis.R*: actual analysis functions
        core.R: defines functions to convert xml into a usable data frame
        setup.R: (TODO) runs a script to make setup easier
        transform.R: grabs data, runs analysis and produces output
    
    README.md
    run: main entry point of the toolkit, run this

# User Interaction

Files marked with `*` represent the files which should be modified by the user. Those with `**` need to be created; more information can be found in the other wiki pages.
