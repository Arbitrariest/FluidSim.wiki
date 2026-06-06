## Structure of arrays
All particles are stored within a structure of arrays. Each particle's identity is its index. Its attributes can then be found at that index in the arrays of attributes such as

std::vector<float> posX <br>
std::vector<float> posY <br>
std::vector<float> posZ <br>
<br>
std::vector<float> velX <br>
std::vector<float> velY <br>
std::vector<float> velZ <br>
<br>
std::vector<float> forceX <br>
std::vector<float> forceY <br>
std::vector<float> forceZ <br>
<br>
std::vector<float> density <br>
std::vector<float> pressure <br>

I split them into x, y, and z since this makes transitioning to GPU easier later.

Consider adding mass and size to the particles, so we can simulate bubbles and foam as well. If we have large scale models, we can even show how bubbles expand when rising due to pressure decreasing.

## Spacial hashing
Particles positions are also stored in a spacial hash. This means their positions are saved in a cell grid (array of cells, each containing a list of all particles in the cell). <br>

Note a particle can easily know what cell it is in by mod/div/flooring its position to get the number of the cell. This means when checking what particles are neighbours, we only need to check nearby cells, not loop through the whole positions array. For example, we can check a 3x3x3 cube of cells centered around the cell the particle is in. This is necessary if we would like to implement SPH (smooth particle hydrodynamics) effectively as it drastically reduces time to search for nearby particles. <br>