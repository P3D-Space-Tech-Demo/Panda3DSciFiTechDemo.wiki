**Description of Core Functionality**

_Python Files_

**1. [common.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/common.py)**
- Initialization Routine
    - Imports
    - Instantiation of ShowBase
    - Scene, Invert, and Metal Shaders
    - Scene Filtering with CommonFilters()
    - Other Initialization Information
    - getOption() and setOption()
    - loadParticles(), start_particles(), and load_particle_config()
    - create_skybox()
    - Event class
    - ResumableTask class (PythonTask)


**2. [fp_ctrl.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/fp_ctrl.py)**
- Initialization Routine
- setKey()
- reset_key_map()
- fp_init()
- do_jump()
- fp_cleanup()
- enable_fp_camera()
- disable_fp_camera()
- pause_fp_camera()
- resume_fp_camera()
- update_cam()
- physics_update()
- make_collision()
- collider_data()
- KeyBindings


**3. [Game.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/Game.py)**
- Initialization Routine
- buildOptionsMenu()
- Game class
    - makeButton()
    - __init__()
    - readOptions()
    - updateSlider()
    - updateCheck()
    - updateMenu()
    - parseOptionVal()
    - getOptionValueString()
    - writeOptions()
    - setOptionData()
    - setOptionWidgets()
    - setOptionValue()
    - setOptionValueFromSlider()
    - setOptionValueFromMenu()
    - addOptionSlider()
    - addOptionCheck()
    - addOptionRadioSet()
    - addOptionMenu()
    - addOptionHeading()
    - updateOptionsCanvasSize()
    - setMusicVolume()
    - setSoundVolume()
    - setResolution()
    - updateTitleForWindowSize()
    - toggleFrameRateMeter()
    - windowUpdated()
    - openMenu()
    - openOptions()
    - openPauseMenu()
    - returnToGame()
    - startGame()
    - startSection()
    - sectionSpecificMenuDone()
    - startSectionInternal()
    - selectSection()
    - restartCurrentSection()
    - gameOver()
    - closeOptionsMenu()
    - closeCurrentMenu()
    - cleanupCurrentSection()
    - destroy()
    - quit()


**4. [holo.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/holo.py)**
- apply_hologram()
- make_wire()
- holo_cleanup()


**5. Ships.py**
- Ships Data


**6. ShipSpec.py**
- ShipSpec class


**7. [section1.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/section1.py)**
- Initialization
- add_section_task()
- remove_section_tasks()
- pause_section_tasks()
- resume_section_tasks()
- pause_section_intervals()
- resume_section_intervals()
- make_simple_spotlight()
- Custom Multi-Array Vertex Format
- create_beam()
- create_beam_connector()
- IdleWorkers class
- Worker class
- WorkerBot class
- WorkerDrone class
- Job class
- Part class
- Elevator class
- DroneCompartment class
- Hangar class
- Section1 class
- initialise()
- KeyBindings


**8. Section2 .py Library**
- CommonValues.py
- EndPortal.py
- Enemy.py
- EnemyShips.py
- Explosion.py
- GameObject.py
- Level.py
- mission.py
- Player.py
- PlayerWeapons.py
- Section2.py
- Spawner.py
- SpecificEnemies.py
- Trigger.py
- UpdatingEffect.py
- Weapon.py


**9. Section3.py**
- Initialization
- /reference Folder


**10. Section4 TBD**