**Description of Core Functionality**

_Python Files_

1. common.py
  |__ Initialization Routine
    |__ Imports
    |__ Instantiation of ShowBase
    |__ Scene, Invert, and Metal Shaders
    |__ Scene Filtering with CommonFilters()
    |__ Other Initialization Information
    |__ getOption() and setOption()
    |__ loadParticles(), start_particles(), and load_particle_config()
    |__ create_skybox()
    |__ Event class
    |__ ResumableTask class (PythonTask)

2. fp_ctrl.py
  |__ Initialization Routine
  |__ setKey()
  |__ reset_key_map()
  |__ fp_init()
  |__ do_jump()
  |__ fp_cleanup()
  |__ enable_fp_camera()
  |__ disable_fp_camera()
  |__ pause_fp_camera()
  |__ resume_fp_camera()
  |__ update_cam()
  |__ physics_update()
  |__ make_collision()
  |__ collider_data()
  |__ KeyBindings

3. Game.py
  |__ Initialization Routine
  |__ buildOptionsMenu()
  |__ Game class
    |__ makeButton()
    |__ __init__()
    |__ readOptions()
    |__ updateSlider()
    |__ updateCheck()
    |__ updateMenu()
    |__ parseOptionVal()
    |__ getOptionValueString()
    |__ writeOptions()
    |__ setOptionData()
    |__ setOptionWidgets()
    |__ setOptionValue()
    |__ setOptionValueFromSlider()
    |__ setOptionValueFromMenu()
    |__ addOptionSlider()
    |__ addOptionCheck()
    |__ addOptionRadioSet()
    |__ addOptionMenu()
    |__ addOptionHeading()
    |__ updateOptionsCanvasSize()
    |__ setMusicVolume()
    |__ setSoundVolume()
    |__ setResolution()
    |__ updateTitleForWindowSize()
    |__ toggleFrameRateMeter()
    |__ windowUpdated()
    |__ openMenu()
    |__ openOptions()
    |__ openPauseMenu()
    |__ returnToGame()
    |__ startGame()
    |__ startSection()
    |__ sectionSpecificMenuDone()
    |__ startSectionInternal()
    |__ selectSection()
    |__ restartCurrentSection()
    |__ gameOver()
    |__ closeOptionsMenu()
    |__ closeCurrentMenu()
    |__ cleanupCurrentSection()
    |__ destroy()
    |__ quit()

4. holo.py
  |__ apply_hologram()
  |__ make_wire()
  |__ holo_cleanup()

5. Ships.py
  |__ Ships Data

6. ShipSpec.py
  |__ ShipSpec class

7. section1.py
  |__ Initialization
  |__ add_section_task()
  |__ remove_section_tasks()
  |__ pause_section_tasks()
  |__ resume_section_tasks()
  |__ pause_section_intervals()
  |__ resume_section_intervals()
  |__ make_simple_spotlight()
  |__ Custom Multi-Array Vertex Format
  |__ create_beam()
  |__ create_beam_connector()
  |__ IdleWorkers class
  |__ Worker class
  |__ WorkerBot class
  |__ WorkerDrone class
  |__ Job class
  |__ Part class
  |__ Elevator class
  |__ DroneCompartment class
  |__ Hangar class
  |__ Section1 class
  |__ initialise()
  |__ KeyBindings

8. Section2 .py Library
  |__ CommonValues.py
  |__ EndPortal.py
  |__ Enemy.py
  |__ EnemyShips.py
  |__ Explosion.py
  |__ GameObject.py
  |__ Level.py
  |__ mission.py
  |__ Player.py
  |__ PlayerWeapons.py
  |__ Section2.py
  |__ Spawner.py
  |__ SpecificEnemies.py
  |__ Trigger.py
  |__ UpdatingEffect.py
  |__ Weapon.py

9. Section3.py
  |__ Initialization
  |__ /reference Folder

10. Section4 TBD