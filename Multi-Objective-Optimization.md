## Goals

Upon completing this tutorial, the user will be familiar with setting up and running an optimization problem that addresses multiple objectives and that uses a penalty function to address a constraint. Consequently, the following capabilities of SU2 will be showcased in this tutorial:
- Multi-objective optimization
- Constraints as penalty functions
- Combining objectives in the adjoint evaluation.

The intent of this tutorial is to introduce multi-objective, single-point optimization and explain how this can be implemented using SU2. This tutorial uses the same geometry and flow conditions as described in the [inviscid supersonic wedge tutorial problem description](Inviscid Supersonic Wedge#problem-setup).


The capabilities of combining multiple objectives and incorporating penalty functions into the adjoint formulation were developed [here](https://purl.stanford.edu/mm280hp6972), and discussed in section 3.4. Please cite this work in addition to the most recent SU2 citation listed on the [SU2 home page](http://su2.stanford.edu/) in any scholarly or published work using these tools. 

## Resources

The mesh (mesh_wedge_inv_FFD.su2) and solution files (solution_flow.dat, solution_adj_combo.dat) for this tutorial can be found in the "su2code/TestCases" repository under cont_adj_euler/wedge/ and the configuration file (inv_wedge_ROE_multiobj.cfg) can be found in the "su2code/SU2" repository under TestCases/cont_adj_euler/wedge/. 

## Tutorial

The following tutorial will walk you through the steps required when running a multi-objective optimization problem with SU2. It is assumed you have already obtained and compiled SU2_CFD. If you have yet to complete these requirements, please see the [Download](https://github.com/su2code/SU2/wiki/Download) and [Installation](https://github.com/su2code/SU2/wiki/Installation) pages.

## Background
### Flow Conditions and Mesh Description
The description of the mesh and boundary conditions can be found in the [[inviscid supersonic wedge tutorial problem description](Inviscid Supersonic Wedge#problem-setup)].
### Configuration File Options
The configuration file options specifying the boundary conditions
Several of the key configuration file options for this simulation are highlighted here. Here we highlight the options required to output one-dimensionalized quantities at a specified marker. 

```
% Outlet boundary marker(s) (NONE = no marker)
% Format: ( outlet marker, back pressure (static), ... )
MARKER_OUTLET= ( outlet, 10000.0 )
...
% Marker(s) of the surface where the functional (Cd, Cl, etc.) will be evaluated
MARKER_MONITORING= (outlet, lower)
...
% Method of one-dimensionalization (AREA, MASSFLOW). Area-weighted average by default.
% In the current version total pressure, temperature, and Mach are only area-averaged. 
KIND_ONE_DIMENSIONALIZATION = AREA
%
% Marker on which to track one-dimensionalized quantities
MARKER_OUT_1D  = (outlet)
```
In this example we are using area-averaged quantities at the outflow, as this is the kind of one-dimensionalization implemented in the adjoint solver. Mass flux averaging is also available. It is important to note that the monitored marker must both be specified as the marker to be one-dimensionalized, and in MARKER_MONITORING. If we were starting this problem form scratch, at this point it would be prudent to run the CFD simulation in order to check that it is running as expected - the averaged total pressure along with other one-dimensionalized quantities should be output to the history file. Next we look at the options used to specify a weighted sum of objectives for the gradient calculation:

```
% Marker(s) of the surface where the functional (Cd, Cl, etc.) will be evaluated
MARKER_MONITORING= (outlet, lower)
...
% For a weighted sum of objectives: separate by commas, add OBJECTIVE_WEIGHT and MARKER_MONITORING in matching order.
OBJECTIVE_FUNCTION = AVG_TOTAL_PRESSURE, DRAG
%
% List of weighting values when using more than one OBJECTIVE_FUNCTION. Separate by commas and match with MARKER_MONITORING.
OBJECTIVE_WEIGHT= -1.0E-7,1.0
```
Note that the order of the lists in each of the three options shown above must match. These options define a weighted sum. The OBJECTIVE_FUNCTION and OBJECTIVE_WEIGHT options are set automatically during the optimization process, and are used for the calculation of the gradient. If we were starting this problem from scratch, at this point we would run the gradient method desired (in this example we use the continuous adjoint), in order to confirm that the gradients are being calculated as expected. When multiple objectives are specified as shown, a single adjoint solution for a 'combo' objective will be calculated, representing the gradient for the weighted sum which will be more efficient in many cases. 

Next the FFD box is defined in order to provide the design variables. The mesh is provided with the FFD box information already included, however when starting from scratch a preprocessing step using SU2_MSH is required, which is described in [[Constrained Optimal Shape Design of a Fixed Wing]].
```
% -------------------- FREE-FORM DEFORMATION PARAMETERS -----------------------%
%
% Tolerance of the Free-Form Deformation point inversion
FFD_TOLERANCE= 1E-10
%
% Maximum number of iterations in the Free-Form Deformation point inversion
FFD_ITERATIONS= 500
%
% FFD box definition: 3D case (FFD_BoxTag, X1, Y1, Z1, X2, Y2, Z2, X3, Y3, Z3, X4, Y4, Z4,
%                              X5, Y5, Z5, X6, Y6, Z6, X7, Y7, Z7, X8, Y8, Z8)
%                     2D case (FFD_BoxTag, X1, Y1, 0.0, X2, Y2, 0.0, X3, Y3, 0.0, X4, Y4, 0.0,
%                              0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0)
FFD_DEFINITION= (MAIN_BOX, 0.5, -0.25, 0, 1.5, -0.25, 0, 1.5, 0.25,  0, 0.5, 0.25,  0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0)
%
% FFD box degree: 3D case (x_degree, y_degree, z_degree)
%                 2D case (x_degree, y_degree, 0)
FFD_DEGREE= (10, 1,0)
%
% Surface continuity at the intersection with the FFD (1ST_DERIVATIVE, 2ND_DERIVATIVE)
FFD_CONTINUITY= 2ND_DERIVATIVE
```

We will now go over the options necessary to specify the optimization problem. In order to optimize for the weighted sum of objectives:
```
% Optimization objective function with scaling factor, separated by semicolons.
% To include quadratic penalty function: use OPT_CONSTRAINT option syntax within the OPT_OBJECTIVE list.
% ex= Objective * Scale
OPT_OBJECTIVE=AVG_TOTAL_PRESSURE*-1E-4; DRAG*1E6
%
% Use combined objective within gradient evaluation: may reduce cost to compute gradients when using the adjoint formulation.
OPT_COMBINE_OBJECTIVE = YES
%
% Optimization constraint functions with scaling factors, separated by semicolons
% ex= (Objective = Value ) * Scale, use '>','<','='
OPT_CONSTRAINT= NONE
%
% Maximum number of iterations
OPT_ITERATIONS= 8
%
% Requested accuracy
OPT_ACCURACY= 1E-6
%
% Upper bound for each design variable
OPT_BOUND_UPPER= 0.1
%
% Lower bound for each design variable
OPT_BOUND_LOWER= -0.1
%
% Optimization design variables, separated by semicolons
DEFINITION_DV= (15, 1.0| lower | MAIN_BOX, 3,0,0,1.0);(15, 1.0| lower | MAIN_BOX, 4,0,0,1.0);(15, 1.0| lower | MAIN_BOX, 5,0,0,1.0);(15, 1.0| lower | MAIN_BOX, 6,0,0,1.0)
```
Where if OPT_COMBINE_OBJECTIVE is not specified to 'YES', then the gradients will be evaluated separately in sequential operations when adjoint methods are used. Under some scenarios this may be preferable, however usually combining the objectives in the gradient evaluation will be faster as it requires only a single adjoint. The example config file provided goes one step further, and instead of a simple weighted sum it demonstrates using a penalty function. Penalty or barrier functions are functions that increase the magnitude of the objective if it has exceeded a constraint, such that as the optimizer attempts to decrease the magnitude of the objective it is also better satisfying the constraints. In SU2, a quadratic penalty is implemented where if the constraint is violated, the square of the difference between the function value and its constraint is added to the objective. A weighting value is used to scale this function. The syntax for adding a penalty function to the objective is simply to append the same option structure used for OPT_CONSTRAINT to the OPT_OBJECTIVE value, as shown here and in the config file used for this tutorial:

```
% To include quadratic penalty function: use OPT_CONSTRAINT option syntax within the OPT_OBJECTIVE list.
% ex= Objective * Scale
OPT_OBJECTIVE=AVG_TOTAL_PRESSURE*-1E-4; (DRAG = 0.05)*1E6
%
% Use combined objective within gradient evaluation: may reduce cost to compute gradients when using the adjoint formulation.
OPT_COMBINE_OBJECTIVE = YES
%
% Optimization constraint functions with scaling factors, separated by semicolons
% ex= (Objective = Value ) * Scale, use '>','<','='
OPT_CONSTRAINT= NONE
```
Other options are similar to those shown in previous tutorials. We will now run the optimization problem, minimizing the total pressure at the outflow surface while constraining the surface drag to equal a specified value.

### Running SU2

To run this test case, follow these steps at a terminal command line:
 1. Move to the directory containing the config file (inv_wedge_ROE_multiobj.cfg) and the mesh file (mesh_wedge_inv_FFD.su2). Make sure that the SU2 tools were compiled, installed, and that their install location was added to your path.
 2. Start the optimization by entering "shape_optimization.py -f inv_wedge_multiobj.cfg" at the command line. This case will run on a single processor, however the user may want to specify multiple processors using '-n 2' appended to the run command for speed. 
 3. SU2 will print the combined objective function value and norm of the gradient at each major iteration of the optimizer. While the optimization is running, the progress of each step can be tracked by backgrounding the job or opening another terminal and examining log files in DESIGNS/ subdirectories that are created during this process. 
 4. The optimization history file (history_project.dat) can be visualized in ParaView or Tecplot. 

By default the continuous adjoint method is used to calculate the gradients. 

### Results

The following images show some results for the supersonic wedge multi-objective optimization problem.
After 7 major iterations, and 9 total iterations, the value of the combined objective, which adds a penalty on the total pressure to the value of the drag evaluated on the lower surface of the volume, is seen to approach a constant value. The dashed lines indicate minor iterations taken in between major iterations of the optimizer.

![Combined Objective History](http://su2.stanford.edu/github_wiki/Combo.png)

Investigating the history of the total pressure, we can see that the total pressure could have obtained a lower value if the constraint had not been present, and that the drag value oscillates about the specified constraint.  

![Total Pressure History](http://su2.stanford.edu/github_wiki/Multiobj_Pt.png)

![Lower Surface Drag History](http://su2.stanford.edu/github_wiki/Multiobj_CD.png)

Note that the 'Cd_lower' value is plotted rather than 'DRAG' because the latter is the total drag, summed over all monitored surfaces including the pressure integrated over the outflow surface. 

The geometry change to the wedge can be seen in the following figure. The shock structure of the flow has changed in order to approach the constraint and lower the total pressure at the outflow.
![Geometry Change](http://su2.stanford.edu/github_wiki/Multiobj_flowcompare.png)

Further iterations are possible, and can be run by modifying the OPT_ITERATIONS settings to a higher iteration number.


