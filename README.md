# Waifai-
import subprocess  def get_connected_devices():     result = subprocess.check_output("arp -a", shell=True).decode()     devices = [line for line in result.split('\n') if "dynamic" in line.lower()]     for d in devices:         print(d)  get_connected_devices()
