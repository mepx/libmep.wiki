    t_mep();

    ~t_mep();

    void set_training_data(t_mep_data *_data);

    void set_validation_data(t_mep_data *_data);

    void set_test_data(t_mep_data *_data);

    // returns the version of the library
    const char * get_version(void);

    // returns the index of the last run (if multiple runs are performed)
    int get_last_run_index(void);

    // returns the number of variables
    int get_num_total_variables(void);

    // sets the number of variables
    void set_num_total_variables(int value);

    // returns true if the process is running, false otherwise
    bool is_running(void);

    // starts the optimization process
    int start(f_on_progress on_generation, f_on_progress on_new_evaluation, f_on_progress on_complete_run);

    // returns the best training error
    double get_best_training_error(int run, int generation);

    // returns the best validation error
    double get_best_validation_error(int run);

    // returns the average (over the entire population) training error
    double get_average_training_error(int run, int generation);

    // returns the running time
    double get_running_time(int run);

    // returns the last generation of a given run (useful when the run has been stopped earlier)
    int get_latest_generation(int run);

    // returns the error on the test data
    double get_test_error(int run);

    // stops the optimization process
    void stop(void);

    // gets the best chromosome
    void get_best(t_mep_chromosome& dest);

    // save statistics to csv file
    int stats_to_csv(const char* file_name);

    // gets the output obtaining by running the best program in a given run against in input
    bool get_output(int run_index, double *inputs, double *outputs);

    void sort_stats_by_running_time(bool ascending);

    void sort_stats_by_training_error(bool ascending);

    void sort_stats_by_validation_error(bool ascending);

    void sort_stats_by_test_error(bool ascending);

    // saves everything to an xml file
    int to_xml(const char* file_name);

    // saves everything to an xml file
    int from_xml(const char* file_name);

    // saves everything to a pugixml node
    int to_pugixml_node(pugi::xml_node parent);

    // loads everything from a pugixml node
    int from_pugixml_node(pugi::xml_node parent);

    void set_operators(t_mep_operators *mep_operators);

    void set_constants(t_mep_constants *mep_constants);

    void set_parameters(t_mep_parameters *mep_parameters);

    // clears everything
    void clear_stats(void);

    // returns the chromosome as a C program
    char* program_as_C(int run_index, bool simplified, double *inputs);

    // returns the number of outputs of the program/
    // currently only problems with 1 output are handled
    int get_num_outputs(void);

    // init operators, parameters and clears all data
    void init(void);

    // returns the number of enabled variables
    int get_num_actual_variables(void);

    // returns true if a particular variable is enable
    bool is_variable_enabled(int index);

    // sets if a particular variable is enabled or not
    void set_variable_enable(int index, bool new_state);

    // returns true if the project has been modified
    bool is_project_modified(void);

    // sets the problem description
    void set_problem_description(const char* value);

    // returns the problem description
    char* get_problem_description(void);

    // sets if the results are cached for all training data
    // caching will speed up the process, but will take much more memmory
    void set_enable_cache_results_for_all_training_data(bool value);

    // gets if the results are cached for all training data
    bool get_enable_cache_results_for_all_training_data(void);

    // returns the memory consumption in bytes
    long long get_memory_consumption(void);

    // returns true if parameters are correct
    bool validate_project(void);

    void compute_list_of_enabled_variables(void);