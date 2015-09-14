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

### Velocity components ###

The velocity components in the *x* and *y* directions (in 2D), and *x*, *y*, and *z* directions in 3D can be calculated using the auxiliary system. These velocity components are calculated using the streamfunction(s), see the governing equations for details.

In the 2D case, two auxiliary variables, *u* and *w*, can be defined for the horizontal and vertical velocity components, respectively. Importantly, these auxiliary variables **must** have constant monomial shape functions (these are referred to as *elemental* variables, as the value is constant over each mesh element). This restriction is due to the gradient of the streamfunction variable(s) being undefined for *nodal* auxiliary variables (for example, those using linear Lagrange shape functions). An example of the input syntax for the 2D case is

    [AuxVariables]
      [./u]
        order = CONSTANT
        family = MONOMIAL
      [../]
      [./w]
        order = CONSTANT
        family = MONOMIAL
      [../]
    []

For the 3D case, there is an additional horizontal velocity component (*v*), so the input syntax is

    [AuxVariables]
      [./u]
        order = CONSTANT
        family = MONOMIAL
      [../]
      [./v]
        order = CONSTANT
        family = MONOMIAL
      [../]
      [./w]
        order = CONSTANT
        family = MONOMIAL
      [../]
    []

The velocity components are calculated by *VelocityDDCAux* AuxKernels, one for each component. For the 2D case, the input syntax is

    [AuxKernels]
      [./uAux]
        type = VelocityDDCAux
        variable = u
        component = x
        streamfunction_variable = streamfunction
      [../]
      [./wAux]
        type = VelocityDDCAux
        variable = w
        component = y
        streamfunction_variable = streamfunction
      [../]
    []

For the 3D case, three AuxKernels are required. Note that both streamfunction variables must be given, in the correct order (*x* then *y*). An example of the input syntax is

    [AuxKernels]
      [./uAux]
        type = VelocityDDCAux
        variable = u
        component = x
        streamfunction_variable = 'streamfunctionx streamfunctiony'
      [../]
      [./vAux]
        type = VelocityDDCAux
        variable = v
        component = y
        streamfunction_variable = 'streamfunctionx streamfunctiony'
      [../]
      [./wAux]
        type = VelocityDDCAux
        variable = w
        component = z
        streamfunction_variable = 'streamfunctionx streamfunctiony'
      [../]
    []
