Every Numbat input file must contain the appropriate variables and kernels (where the equations are implemented).

A working example of a 2D problem can be found at https://github.com/cpgr/numbat/blob/master/examples/2D/2Dddc.i

A working example of a 3D problem can be found at https://github.com/cpgr/numbat/blob/master/examples/3D/3Dddc.i

Details of the input file syntax are given below.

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

For 3D models, an additional *DarcyDDC* kernel is required for the additional stream function variable. An example of the kernels block for a 3D isotropic model is

    [Kernels]
      [./ThreeDDarcyDDCx]
        type = DarcyDDC
        variable = streamfunctionx
        concentration_variable = concentration
        component = x
      [../]
      [./ThreeDDarcyDDCy]
        type = DarcyDDC
        variable = streamfunctiony
        concentration_variable = concentration
        component = y
      [../]
      [./ThreeDConvectionDiffusionDDC]
        type = ConvectionDiffusionDDC
        variable = concentration
        streamfunction_variable = 'streamfunctionx streamfunctiony'
        coeff_tensor = '1 0 0 0 1 0 0 0 1'
      [../]
      [./TimeDerivative]
        type = TimeDerivative
        variable = concentration
      [../]
    []

In the 3D case, it is important to note that the *DarcyDDC* kernel must specify the component that it applies to, and that the *streamfunction_variable* keyword in the *ConvectionDiffusionDDC* kernel must contain both *streamfunction* variables ordered by the *x* component then the *y* component.