###Data Processing -###

1. All CSVs can be stored at `data/csv/`. You can have a look at `RunDataParsing.m` and 'CombineTable.m' files for a basic structure of reading multiple CSVs and joining them into single table. Although, every dataset requires some specific processing steps that are not added to these scripts.  

2. All .mat data files can be stored at `data/mat/`.

###Learning the model - ###

1. Get the data and split it into training and test. 

2. Instantiate the LoopyModelCollection object that runs the algorithm. 

```
   % if structure_type is 'loopy'
   if strcmp(params.structure_type, 'loopy')
        model_collection = LoopyModelCollection(x_train, x_test, ...
            's_lambda_count',params.s_lambda_count, ...
            's_lambda_min',params.s_lambda_min, ...
            's_lambda_max',params.s_lambda_max, ...
            'density_count',params.density_count, ...
            'density_min',params.density_min, ...
            'density_max',params.density_max, ...
            'p_lambda_count',params.p_lambda_count, ...
            'p_lambda_min',params.p_lambda_min, ...
            'p_lambda_max',params.p_lambda_max);
    % if structure_type is 'tree' or 'naive'
    else 
        % when training a tree or naive bayes model there is no need for 
        % density and structure lambda
        model_collection = LoopyModelCollection(x_train, x_test, ...
            'p_lambda_count',params.p_lambda_count, ...
            'p_lambda_min',params.p_lambda_min, ...
            'p_lambda_max',params.p_lambda_max);
    end
```

3. Structure Learning
```
    if strcmp(params.structure_type, 'loopy')
        % learn loopy models
        model_collection = model_collection.do_loopy_structure_learning();
    elseif strcmp(params.structure_type, 'naive')
        % Structure with no edges, i.e. naive bayes model
        model_collection = model_collection.do_naive_bayes_structure_learning();
    else
        % learn tree model (learns single structure)
        model_collection = model_collection.do_chowliu_structure_learning();
    end
```

4. Parameter Estimation (Tang,2005)
```
   model_collection = model_collection.do_parameter_estimation( ...
        'BCFW_max_iterations', params.BCFW_max_iterations, ...
        'compute_true_logZ', params.compute_true_logZ, ...
        'reweight_denominator', params.reweight_denominator);
```