Every Numbat input file must contain the appropriate variables and kernels (where the equations are implemented).

## Variables ##

For a 2D model, the simulation must have two variables: *concentration* and *streamfunction*. This can be implemented in the input file using the following code:

    [Variables]  
      [./concentration]  
      [../]  
      [./streamfunction]  
      [../]  
    []    

For a 3D model, three variables are required: one *concentration* variable and two *streamfunction* variables corresponding to the *x* and *y* components. This can be implemented in the input file using:

    [Variables]  
      [./concentration]  
      [../]  
      [./streamfunctionx]  
      [../]  
      [./streamfunctiony]  
      [../]  
    []    

### Kernels ###

Three kernels are required for a 2D model: a *DarcyDDC* kernel for the *streamfunction* variable, a *ConvectionDiffusionDDC* kernel for the *concentration* variable, and a *TimeDerivative* kernel also for the *concentration* variable. An example for an isotropic model is

    [Kernels]
      [./TwoDDarcyDDC]
        type = DarcyDDC
        variable = streamfunction
        concentration_variable = concentration
      [../]
      [./TwoDConvectionDiffusionDDC]
        type = ConvectionDiffusionDDC
        variable = concentration
        streamfunction_variable = streamfunction
        coeff_tensor = '1 0 0 0 1 0 0 0 1'
      [../]
      [./TimeDerivative]
        type = TimeDerivative
        variable = concentration
      [../]
    []