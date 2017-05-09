## Goals

Upon completing this tutorial, the user will be familiar with setting up and running an optimization problem that addresses multiple objectives and that uses a penalty function to address a constraint. Consequently, the following capabilities of SU2 will be showcased in this tutorial:
- Multi-objective optimization
- Constraints as penalty functions
- Combining objectives in the adjoint evaluation.

The intent of this tutorial is to introduce multi-objective, single-point optimization and explain how this can be implemented using SU2. This tutorial uses the same geometry and flow conditions as described in the [[inviscid supersonic wedge tutorial problem description](Inviscid Supersonic Wedge#problem-setup)].

## Resources

The mesh (mesh_wedge_inv_FFD.su2) and solution files (solution_flow.dat, solution_adj_combo.dat) for this tutorial can be found in the "su2code/TestCases" repository under cont_adj_euler/wedge/ and the configuration file (inv_wedge_ROE_multiobj.cfg) can be found in the "su2code/SU2" repository under TestCases/cont_adj_euler/wedge/. 

## Tutorial

The following tutorial will walk you through the steps required when running a multi-objective optimization problem with SU2. It is assumed you have already obtained and compiled SU2_CFD. If you have yet to complete these requirements, please see the [Download](https://github.com/su2code/SU2/wiki/Download) and [Installation](https://github.com/su2code/SU2/wiki/Installation) pages.

## Background
## Problem Setup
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
MARKER_OUT_1D = outflow
KIND_ONE_DIMENSIONALIZATION = AREA
MARKER_MONITORING = outflow, lower
```
In this example we are using area-averaged quantities at the outflow. The other implemented option is mass-flux averaging. Other methods of one-dimensionalization are available in literature, however they have not been implemented in SU2. It is important to note that the monitored marker must both be specified as the marker to be one-dimensionalized, and in MARKER_MONITORING. If we were starting this problem form scratch, at this point it would be prudent to run the CFD simulation in order to check that it is running as expected - the averaged total pressure along with other one-dimensionalized quantities should be output to the history file. Next we look at the options used to specify a weighted sum of objectives for the gradient calculation:

```
MARKER_MONITORING = outflow, lower
OBJECTIVE_FUNCTION = AVG_TOTAL_PRESSURE, DRAG
OBJECTIVE_WEIGHT = 
```
Note that the order of the lists in each of the three options shown above must match. These options define a weighted sum. The OBJECTIVE_FUNCTION and OBJECTIVE_WEIGHT options are set automatically during the optimization process, and are used for the calculation of the gradient. If we were starting this problem from scratch, at this point we would run the gradient method desired (in this example we use the continuous adjoint), in order to confirm that the gradients are being calculated as expected. When multiple objectives are specified as shown, a single adjoint solution for a 'combo' objective will be calculated, representing the gradient for the weighted sum. We will now go over the options necessary to specify the optimization problem. In order to optimize for the weighted sum of objectives:
```
OPT_OBJECTIVE = AVG_TOTAL_PRESSURE*1E-4; DRAG*1E4
OPT_COMBINE_OBJECTIVE = YES
```
If OPT_COMBINE_OBJECTIVE is not specified to 'YES', then the gradients will be evaluated separately in sequential operations when adjoint methods are used. Under some scenarios this may be preferable, however usually combining the objectives in the gradient evaluation will be faster as it requires only a single adjoint. The example config file provided goes one step further, and instead of a simple weighted sum it demonstrates using a penalty function. Penalty or barrier functions are functions that increase the magnitude of the objective if it has exceeded a constraint, such that as the optimizer attempts to decrease the magnitude of the objective it is also better satisfying the constraints. In SU2, a quadratic penalty is implemented where if the constraint is violated, the square of the difference between the function value and its constraint is added to the objective. A weighting value is used to scale this function. The syntax for adding a penalty function to the objective is simply to append the same option structure used for OPT_CONSTRAINT to the OPT_OBJECTIVE value, as shown here:

```
OPT_OBJECTIVE = AVG_TOTAL_PRESSURE*1E-4; (DRAG = 0.45) *1E4
OPT_CONSTRAINT = NONE
OPT_COMBINE_OBJECTIVE = YES
```
Other options are similar to those shown in previous tutorials. 

### Running SU2

To run this test case, follow these steps at a terminal command line:
 1. Move to the directory containing the config file (inv_wedge_ROE_multiobj.cfg) and the mesh file (mesh_wedge_inv_FFD.su2). Make sure that the SU2 tools were compiled, installed, and that their install location was added to your path.
 2. Start the optimization by entering "shape_optimization.py -f inv_wedge_multiobj.cfg" at the command line. This case will run on a single processor, however the user may want to specify multiple processors using '-n 2' appended to the run command for speed. 
 3. SU2 will print the combined objective function value and norm of the gradient at each major iteration of the optimizer. While the optimization is running, the progress of each step can be tracked by backgrounding the job or opening another terminal and examining log files in DESIGNS/ subdirectories that are created during this process. 
 4. The optimization history file (history_project.dat) can be visualized in ParaView or Tecplot. 

### Results

The following images show some results for the supersonic wedge multi-objective optimization problem.
After 8 major iterations the value of the combined objective, which adds a penalty on the total pressure to the value of the drag evaluated on the lower surface of the volume, is seen to approach a constant value. The dashed lines indicate minor iterations taken in between major iterations of the optimizer.

![Combined Objective History](http://su2.stanford.edu/github_wiki/Combo.png)

Investigating the history of the total pressure, we can see that the total pressure could have obtained a lower value if the constraint had not been present, and that the drag value oscillates about the specified constraint.  

![Total Pressure History](http://su2.stanford.edu/github_wiki/Multiobj_Pt.png)

![Lower Surface Drag History](http://su2.stanford.edu/github_wiki/Multiobj_CD.png)

Note that the 'Cd_lower' value is plotted rather than 'DRAG' because the latter is the total drag, summed over all monitored surfaces including the pressure integrated over the outflow surface. 

The geometry change to the wedge can be seen in the following figure. The shock structure of the flow has changed in order to approach the constraint and lower the total pressure at the outflow.
![Geometry Change](http://su2.stanford.edu/github_wiki/Multiobj_flowcompare.png)


