**Description of Core Functionality**

_Python Files_

**1. [common.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/common.py)**
- Initialisation Routine
    - Imports
    - Instantiation of ShowBase
    - Scene, Invert, and Metal Shaders
    - Scene Filtering with CommonFilters()
    - Other Initialisation Information
    - getOption() and setOption()
    - loadParticles(), start_particles(), and load_particle_config()
    - create_skybox()
    - Event class
    - ResumableTask class (PythonTask)


**2. [fp_ctrl.py](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/fp_ctrl.py)**
- Initialisation Routine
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
- Initialisation Routine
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
- Initialisation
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
    - pop() classmethod
    - add() classmethod
    - clear() classmethod
- Worker class
    - __init__()
    - destroy()
    - reset_energy_beams()
    - shoot_energy_beams()
    - move_to_elevator()
    - continue_job()
    - do_job()
        - deactivation_task()
        - generate_part()
        - activate_generator()
        - deactivate_generator()
    - get_nearest_elevator()
    - set_part
- WorkerBot class
    - __init__()
    - move()
        - job_func()
- WorkerDrone class
    - __init__()
    - destroy()
    - wobble()
    - stop_wobble()
    - move()
        - job_func()
    - exit_compartment()
    - fly_up()
- Job class
    - __init__()
    - __bool__()
    - __len__()
    - create_mirror()
    - done()
    - next_job_index()
    - notify_part_done()
    - get_next_part()
- Part class
    - __init__()
    - destroy()
    - solidify()
    - reset_size()
    - move_to_ship()
- Elevator class
    - __init__()
    - raise_platform()
    - lower_platform()
    - open_iris()
    - close_iris()
    - await_bot()
    - raise_bot()
        - open_iris()
        - raise_if_none_waiting()
    - lower_bot()
    - add_request()
    - handle_next_request()
    - handle_requests() classmethod
- DroneCompartment class
    - __init__()
    - destroy()
    - open_iris()
    - close_iris()
    - release_drone()
        - request()
    - add_request()
    - handle_next_request()
- Hangar class
    - __init__()
        - remove_door_open_intervals()
        - remove_door_close_intervals()
        - hide_corridor()
        - close_entrance_doors()
        - open_entrance_doors()
    - create_support_structure()
    - create_corridor()
    - add_containers()
    - destroy()
    - pulsate_emitters()
    - lower_panel()
    - slide_panel()
    - raise_elevator_platform()
    - deactivate_forcefield()
    - lower_elevator_platform()
    - raise_panel()
    - raise_stairs()
- Section1 class
    - __init__()
        - enable_orbital_cam()
        - cam_switch()
    - start_jobs()
    - parse_job_schedule()
    - move_camera()
    - setup_elevator_camera()
    - add_primitive()
    - add_mirror_job
    - check_job()
    - check_workers_done()
    - pauseGame()
    - resumeGame()
    - destroy_holo_ship()
    - destroy()
- initialise()
- KeyBindings


**8. [Section2 .py Library](https://github.com/P3D-Space-Tech-Demo/Panda3DSciFiTechDemo/wiki/Section2-.py-Library)**
- CommonValues.py
- EndPortal.py
    - create_sphere()
    - SphericalPortalSystem class
        - __init__()
        - update_portal_cam()
        - destroy()
- Enemy.py
    - Enemy class
        - __init__()
        - setupExplosion()
        - setFlinchPool()
        - resetFlinchCounter()
        - alterHealth()
        - flinch()
        - update()
        - runLogic()
        - attackPerformed()
        - onDeath()
        - destroy()
    - FighterEnemy class
        - __init__()
        - runLogic()
        - destroy()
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
- Initialisation
- /reference Folder


**10. Section4 TBD**