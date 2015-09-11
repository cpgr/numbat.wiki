Every Numbat input file must contain the appropriate variables and kernels (where the equations are implemented).

## Variables ##

For a 2D model, the simulation must have two variables: *concentration* and *streamfunction*. This can be implemented in the input file using the following code:

    [Variables]  
      [./concentration]  
      [../]  
      [./streamfunction]  
      [../]  
    []    
