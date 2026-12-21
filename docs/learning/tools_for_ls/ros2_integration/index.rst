.. _datax-ros2-integration:

Ecosystem Support: ROS2
-----------------------

We wanted the curve tracer from the earlier sections running on
`ROS2 <https://docs.ros.org/>`__ too, and it does: the sweep maps naturally
onto a few nodes that set a voltage and read one back. We'll leave that one to
you as an exercise, since the pieces below are everything you need for it. But
a one-shot sweep doesn't really use what ROS2 is good at, and we wanted
something a bit more robotty. ROS2 shines when several small programs have to talk
to each other continuously, so we picked a problem with a feedback loop in it.

In this section we take the brains out of a basic RC servo and replace them
with a **PID controller** written as ROS2 nodes. The ADALM-LSMSPG drives the
servo motor with the AD5592r DAC and reads the servo's position back through
an AD5592r ADC channel. Everything between the two, including the control law,
is ordinary ROS2 code that never touches libiio.

.. note::

   The ``adi_iio`` package handles all of the low-level IIO communication.
   Application nodes only publish, subscribe and call services, so no libiio
   knowledge is needed to follow this section.

Hardware Prerequisites
^^^^^^^^^^^^^^^^^^^^^^

- **Raspberry Pi 5** running ADI Kuiper Linux, with the ADALM-LSMSPG attached
  through the 40-pin ribbon cable
- A **basic RC servo** with its control electronics removed, so that the DC
  motor and the position potentiometer are accessible

The signal path is shown in the control loop diagram under
`Architecture Overview`_. In short:

- **Drive:** AD5592r DAC channel 4 feeds a motor driver (an H-bridge) that
  powers the servo's DC motor.
- **Feedback:** the servo's position potentiometer is still coupled to the
  motor shaft. Its wiper goes to AD5592r ADC channel 5.

From the software's point of view, only two AD5592r channels are involved:

.. list-table::
   :header-rows: 1
   :widths: 20 25 55

   * - Channel
     - IIO attribute
     - Role
   * - DAC 4
     - ``ad5592r/output_voltage4/raw``
     - Motor drive, 0 to 2.5 V. **1.25 V means "motor stopped"**; above that the
       motor turns one way, below it the other.
   * - ADC 5
     - ``ad5592r/input_voltage5/raw``
     - Position feedback from the potentiometer, 0 to 2.5 V, mapped to 0 to
       180 degrees.

Software Prerequisites
^^^^^^^^^^^^^^^^^^^^^^

- **Docker** and **Docker Compose** on the Raspberry Pi, with your user in the
  ``docker`` group (log out and back in after adding it):

  .. code-block:: bash

     analog@analog:~$ sudo apt update
     analog@analog:~$ sudo apt install docker.io docker-compose
     analog@analog:~$ sudo usermod -aG docker $USER

- The ADALM-LSMSPG device tree overlay enabled. If you ran the workshop setup
  script, this is already done; otherwise add the following to
  ``/boot/firmware/config.txt`` (``/boot/config.txt`` on older images) under
  ``[all]`` and reboot:

  .. code-block:: text

     dtoverlay=rpi-adalm-lsmspg

- The `adi_ros2 <https://github.com/analogdevicesinc/adi_ros2>`__ repository,
  which builds the base Docker image with ROS2 and the ``adi_iio`` package
- The `iio_ros2 <https://github.com/analogdevicesinc/iio_ros2>`__ repository
  (its default ``lyrical`` branch), which contains the servo example

.. code-block:: bash

   analog@analog:~$ git clone --recurse-submodules https://github.com/analogdevicesinc/adi_ros2.git
   analog@analog:~$ git clone https://github.com/analogdevicesinc/iio_ros2.git

Architecture Overview
^^^^^^^^^^^^^^^^^^^^^

There are five nodes. ``adi_iio_node`` is the only one that talks to the
hardware; the other four form the control loop:

.. figure:: pid_controller_diagram.png
   :align: center

   The servo control loop. Blue arrows carry the feedback signal.

``adi_iio_node`` connects to the IIO context and exposes every device
attribute to ROS2, either as a **service** (one-off reads and writes) or as a
**topic** (continuous streaming, enabled on request). The four application
nodes are small:

- ``step_generator`` publishes a list of target angles, holding each one for a
  set time, on ``/servo/setpoint``.
- ``servo_feedback`` streams the ADC reading, converts it to an angle and
  publishes it as a ``sensor_msgs/JointState`` on ``/servo/joint_state``.
- ``pid_controller`` compares the setpoint with the measured angle and
  publishes the corrected drive level on ``/servo/position_cmd``.
- ``servo_commander`` converts that drive level to a raw DAC code and writes it
  to the AD5592r.

Because every connection is a named topic, any of these nodes can be replaced
(a joystick instead of ``step_generator``, an encoder instead of the
potentiometer) without touching the others.

Step 1: Verify the Hardware
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Before involving ROS2, confirm that Kuiper sees the ADALM-LSMSPG:

.. code-block:: bash

   analog@analog:~$ iio_info -u local:

You should see the ``ad5592r``, ``ad5593r`` and ``lm75`` devices. If not,
check that the device tree overlay is enabled and the ribbon cable is seated.

Step 2: Build the Docker Images
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The example is built on top of the ``adi_ros2`` base image. Build that first,
selecting the ``lyrical`` ROS2 distribution:

.. code-block:: bash

   analog@analog:~$ cd adi_ros2
   analog@analog:~/adi_ros2$ ROS_DISTRO=lyrical docker compose -f compose.build.yml build base

Then build the example image:

.. code-block:: bash

   analog@analog:~$ cd iio_ros2/examples/adalm_lsmspg/docker
   analog@analog:~/iio_ros2/examples/adalm_lsmspg/docker$ docker compose build

This produces an ``adalm_lsmspg:latest`` image containing ROS2, the
``adi_iio`` package and the ``adalm_lsmspg`` package (the four nodes above plus
their launch files).

Step 3: Run the Demo
^^^^^^^^^^^^^^^^^^^^

.. warning::

   The motor starts turning as soon as the nodes come up. Make sure the servo
   is free to move through its range before continuing.

.. code-block:: bash

   analog@analog:~/iio_ros2/examples/adalm_lsmspg/docker$ docker compose up

``compose.yml`` defines three services:

.. code-block:: yaml
   :caption: compose.yml (abridged)

   services:
     adi_iio:
       command: ros2 run adi_iio adi_iio_node --ros-args -p uri:="ip:127.0.0.1"

     demo:
       depends_on:
         - adi_iio
       command: >
         bash -c "sleep 3 && ros2 launch adalm_lsmspg adalm_lsmspg_bringup.launch.py"

     shell:
       command: bash
       profiles:
         - debug

- ``adi_iio`` starts ``adi_iio_node``, which connects to the IIO context of the
  Pi itself (``ip:127.0.0.1``, through the IIO daemon).
- ``demo`` waits three seconds for that node to come up, then runs the bringup
  launch file.
- ``shell`` is only started on request (``--profile debug``) and gives you a
  ROS2 command line inside the same environment.

The bringup launch file does two things. First,
``adalm_lsmspg_config.launch.py`` calls the ``AttrWriteString`` service to set
the scale of DAC channel 4 and ADC channel 5, and parks the DAC at raw code
2048 (1.25 V) so the motor is stopped. Then, after a two second delay, it
starts the four application nodes.

With the servo wired up, you will see it step between a series of positions,
spending one second at each, while the PID controller logs setpoint, measured
angle, error and output once per second. Here is ours, wagging a tail:

.. video:: worlds_silliest_tailwagger.mp4

.. note::

   If you are wondering why `Azrael <https://smurfs.fandom.com/wiki/Azrael>`__
   is wagging its tail instead of a servo horn doing something sensible: we
   are Smurf fans here.

Leave this terminal running and open a second one for the next steps.

Step 4: Inspect the ROS2 System
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Open a shell inside the same environment:

.. code-block:: bash

   analog@analog:~/iio_ros2/examples/adalm_lsmspg/docker$ docker compose run --rm shell

List the running nodes. You should see ``/adi_iio_node`` plus the four
application nodes:

.. code-block:: bash

   root@analog:/# ros2 node list

List the topics. The ``servo/...`` topics belong to the control loop, while
``ad5592r/...`` topics are created by ``adi_iio_node`` when a node asks it to
stream an attribute:

.. code-block:: bash

   root@analog:/# ros2 topic list

Watch the measured position, then the PID controller's internals:

.. code-block:: bash

   root@analog:/# ros2 topic echo /servo/joint_state
   root@analog:/# ros2 topic echo /servo/pid_state

``/servo/pid_state`` is a ``Float64MultiArray`` holding
``[error, p_term, i_term, d_term, output]``. Watching it as the setpoint
changes shows exactly which term is doing the work at each moment.

You can also talk to the hardware directly through the ``adi_iio_node``
services, for example to read the temperature sensor:

.. code-block:: bash

   root@analog:/# ros2 service call /adi_iio_node/AttrReadString adi_iio/srv/AttrReadString \
       "{attr_path: 'lm75/input_temp0/raw'}"

Step 5: Tune the Controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The gains are ordinary ROS2 parameters, and ``pid_controller`` re-reads them on
every iteration of its loop, so you can tune the servo while it runs:

.. code-block:: bash

   root@analog:/# ros2 param get /pid_controller kp
   root@analog:/# ros2 param set /pid_controller kp 2.0
   root@analog:/# ros2 param set /pid_controller kd 0.1

Things to try:

- Raise ``kp`` until the servo starts to overshoot and oscillate, then back it
  off.
- Raise ``kd`` to damp the overshoot.
- Set ``ki`` to zero and see whether the servo settles short of the setpoint,
  then bring it back.
- If more drive pushes the position the *wrong* way (the motor or the
  potentiometer is wired the other way around), set ``sign`` to ``-1.0``
  instead of rewiring.

Step 6: Cleanup
^^^^^^^^^^^^^^^

Stop the demo with ``Ctrl+C`` in the terminal running ``docker compose up``, or
from another terminal:

.. code-block:: bash

   analog@analog:~/iio_ros2/examples/adalm_lsmspg/docker$ docker compose down

When ``servo_commander`` shuts down it writes the midpoint code to the DAC
first, so the motor is stopped when the demo exits.

How the Code Works
^^^^^^^^^^^^^^^^^^

The source is in
`examples/adalm_lsmspg <https://github.com/analogdevicesinc/iio_ros2/tree/lyrical/examples/adalm_lsmspg>`__.
Each node is a short Python file; the interesting parts are below.

Talking to IIO: servo_feedback and servo_commander
""""""""""""""""""""""""""""""""""""""""""""""""""

Both nodes use the same three ``adi_iio_node`` services:

- ``AttrReadString`` reads an attribute once (here, the ``scale``).
- ``AttrWriteString`` writes an attribute once.
- ``AttrEnableTopic`` / ``AttrDisableTopic`` start and stop streaming an
  attribute. For an input attribute this creates a ``<attr_path>/read`` topic;
  for an output attribute, a ``<attr_path>/write`` topic.

``servo_feedback`` asks for the ADC to be streamed at its own loop rate, then
subscribes to the resulting topic:

.. code-block:: python
   :caption: servo_feedback.py

   enable = AttrEnableTopic.Request()
   enable.attr_path = self.get_parameter('position_adc_raw').value
   enable.loop_rate = 1.0 / self.timer_period
   self.attr_enable_topic_client.call_async(enable)

   self.position_raw_sub = self.create_subscription(
       String,
       f"{self.get_parameter('position_adc_raw').value}/read",
       self.position_raw_callback,
       self.qos,
   )

On each timer tick it converts the raw code to millivolts with the scale it
read at startup, maps that to degrees, and publishes a ``JointState`` in
radians:

.. code-block:: python
   :caption: servo_feedback.py

   measured_angle = self.voltage_to_angle(self.position_raw * self.position_scale)

   joint_msg = JointState()
   joint_msg.header.stamp = self.get_clock().now().to_msg()
   joint_msg.name = ['servo_joint']
   joint_msg.position = [math.radians(measured_angle)]
   self.joint_pub.publish(joint_msg)

``servo_commander`` does the reverse. It enables the ``/write`` topic for the
DAC and, for every position command, converts degrees to millivolts to a raw
DAC code, then publishes the code:

.. code-block:: python
   :caption: servo_commander.py

   angle = msg.data
   voltage_mv = self.angle_to_voltage_mv(angle)
   raw_value = min(4095, max(0, int(voltage_mv / self.scale)))

   write_msg = String()
   write_msg.data = str(raw_value)
   self.dac_write_pub.publish(write_msg)

The 0 to 180 degree range maps linearly onto the 0 to 2.5 V range of the DAC
and ADC, which is why 90 degrees (1.25 V) is the "motor stopped" point.

The control law: pid_controller
"""""""""""""""""""""""""""""""

``pid_controller`` runs a timer at 20 Hz. Each tick it computes the error
between the latest setpoint and the latest measured angle, then the three
terms:

.. code-block:: python
   :caption: pid_controller.py

   error = self.setpoint - self.measured_deg

   # Derivative on measurement: -d(measured)/dt
   if dt > 0.0:
       self.error_integral += error * dt
       self.error_integral = max(-integral_max, min(integral_max, self.error_integral))
       measured_derivative = (self.measured_deg - self.prev_measured) / dt

   p_term = kp * error
   i_term = ki * self.error_integral
   d_term = -kd * measured_derivative
   output = midpoint + sign * (p_term + i_term + d_term)
   output_clamped = max(output_min, min(output_max, output))

Three details are worth pointing out:

- The output is centred on ``midpoint`` (90, i.e. 1.25 V). The controller is not
  commanding a *position*; it is commanding how hard to drive the motor, and a
  zero PID sum means "stop".
- The integral is clamped (``integral_max``) and reset whenever the setpoint
  changes, which stops it winding up while the servo travels between targets.
- The derivative acts on the measurement rather than the error, so a step in
  the setpoint doesn't produce a sudden kick in the output.

The result is published on ``/servo/position_cmd`` for ``servo_commander``, and
all five internal values are published on ``/servo/pid_state`` for inspection.

The test signal: step_generator
"""""""""""""""""""""""""""""""

``step_generator`` cycles through a list of angles with a fixed dwell time. The
launch file feeds it the same sweep used in the earlier Python example,
625 mV to 1825 mV in 200 mV steps, converted to degrees:

.. code-block:: python
   :caption: adalm_lsmspg_bringup.launch.py

   'setpoints': [mv * 180.0 / 2500.0 for mv in range(625, 1875, 200)],
   'dwell_time': 1.0,

When to Use ROS2
^^^^^^^^^^^^^^^^

ROS2 is the right choice when the IIO device is part of a larger robotic or
automation system that needs distributed processing, standardized
communication, or integration with other ROS2 packages (navigation, control,
perception, and so on). The control loop here runs at 20 Hz with Python nodes
and Docker in the middle, which is plenty for a hobby servo but is *soft*
real-time: for tighter loops, move the control law closer to the hardware.
