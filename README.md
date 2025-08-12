
---

**📝 src/p2p_audio_call.py** (Polished with clean stop + minor improvements)  
```python
import socket
import pyaudio
import threading


class P2PAudioCall:
    def __init__(self, host='0.0.0.0', audio_port=5000,
                 chunk_size=1024, sample_rate=44100, channels=1):
        self.chunk_size = chunk_size
        self.sample_rate = sample_rate
        self.channels = channels
        self.host = host
        self.audio_port = audio_port
        self.running = False

        self.p = pyaudio.PyAudio()

        self.input_stream = self.p.open(
            format=pyaudio.paInt16,
            channels=self.channels,
            rate=self.sample_rate,
            input=True,
            frames_per_buffer=self.chunk_size
        )

        self.output_stream = self.p.open(
            format=pyaudio.paInt16,
            channels=self.channels,
            rate=self.sample_rate,
            output=True,
            frames_per_buffer=self.chunk_size
        )

        self.send_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        self.receive_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        self.receive_socket.bind((self.host, self.audio_port))
        self.receive_socket.settimeout(1.0)  # Prevent blocking forever

    def connect_to_peer(self, peer_ip, peer_port):
        self.peer_address = (peer_ip, peer_port)

    def send_audio(self):
        while self.running:
            try:
                data = self.input_stream.read(self.chunk_size, exception_on_overflow=False)
                self.send_socket.sendto(data, self.peer_address)
            except Exception as e:
                print(f"Send error: {e}")
                break

    def receive_audio(self):
        while self.running:
            try:
                data, _ = self.receive_socket.recvfrom(self.chunk_size * self.channels * 2)
                self.output_stream.write(data)
            except socket.timeout:
                continue
            except Exception as e:
                print(f"Receive error: {e}")
                break

    def start_call(self):
        self.running = True
        send_thread = threading.Thread(target=self.send_audio)
        receive_thread = threading.Thread(target=self.receive_audio)

        send_thread.start()
        receive_thread.start()

        try:
            send_thread.join()
            receive_thread.join()
        except KeyboardInterrupt:
            self.stop_call()

    def stop_call(self):
        self.running = False
        self.input_stream.stop_stream()
        self.input_stream.close()
        self.output_stream.stop_stream()
        self.output_stream.close()
        self.send_socket.close()
        self.receive_socket.close()
        self.p.terminate()


def main():
    local_port = 5000
    peer_ip = input("Enter peer IP address: ")
    peer_port = int(input("Enter peer port: "))

    audio_call = P2PAudioCall(audio_port=local_port)
    audio_call.connect_to_peer(peer_ip, peer_port)

    print("Starting P2P Audio Call... (Press Ctrl+C to stop)")
    audio_call.start_call()


if __name__ == "__main__":
    main()
