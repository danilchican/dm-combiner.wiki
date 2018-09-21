# HOME

* Available commands and params for them (not finished yet):
  
       1. 'k-means': ['n_clusters', 'max_iter', 'init', 'random_state'],
       2. 'load': ['path', 'data_type', 'columns'],
       3. 'save': ['data_type'],
       4. 'normalize': ['norm', 'axis', 'copy', 'return_norm'],
       5. 'scale': ['axis', 'with_mean', 'with_std', 'copy'],
       6. 'pca': ['n_components'],

* Json Example 

        json_ob = {
          'command_1': {
          'name': 'load',
          'framework': 'scikit',

          'params': {
           },
        }, 
        'command_2': {
           'name': 'k-means',
           'framework': 'scikit',

           'params': {
              'n_clusters': 2
            },
          },
 
        'command_3': {
           'name': 'save',
           'framework': 'scikit',

           'params': {
              'data_type': 'DataType',
            },
         },
      }