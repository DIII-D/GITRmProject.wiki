## Required Input Files for GITRm

GITRm requires a series of input files to run simulations effectively. Below is a breakdown of these files:

### 1. **GITRm Executable**
The main executable file for running simulations.

### 2. **Mesh File**
- **Format:** OmegaH  
- **Purpose:** Represents the computational domain for the simulation.

### 3. **Partition File**
- **Format:** `.nc`  
- **Purpose:** Divides the mesh into smaller domains and assigns each partition to a different GPU.

### 4. **Background Plasma Profiles**
- **Format:** `.nc`  
- **Purpose:** Contains essential plasma parameters such as density, temperature, and gradients.

### 5. **Magnetic Field File**
- **Purpose:** Derived from magnetic equilibrium reconstructions and used to simulate the plasma background.

### 6. **Sputtered Flux Profile**
- **Purpose:** Specifies spatial sampling distribution for the transported species at the start of the simulation.

### 7. **LU File**
- **Purpose:** Maps plasma background data to the OmegaH mesh of GITRm.  
- **Note:** This file must be regenerated if the geometry or plasma background changes (script available in `pyGITRm`).

### 8. **ADAS Rates Files**
- **Format:** One `.nc` file per species  
- **Purpose:** Includes ionization and recombination rates for each simulated particle.

### 9. **Surface Model File(s)**
- **Purpose:** Contains models for sputtered species and material mixing.  
- **Note:** Multiple files can be used if required, you can choose the model to use in the Input Configuration Files (read below).

### 10. **Particle Initializer File (Optional)**
- **Purpose:** Defines initial particle velocities, positions, and attributes.  
- **Note:** Usually inferred from other files and not commonly used, but available as an option.

---

## Input Configuration Files

Once the required input files are ready, two additional files are used to configure and execute the simulation:

### 1. **`inputconfig` File**
- **Purpose:** Sets input options, including:
  - Number of particles
  - Species
  - Sheath model
  - Sputtered distribution
  - Other parameters
  - ...

### 2. **`run.sh` File**
- **Purpose:** Contains run commands and a list of all required input files.
