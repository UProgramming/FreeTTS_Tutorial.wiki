## Welcome to the FreeTTS_Tutorial wiki!

Step1: Open Eclipse 

Step2: Create a new java Project

Step3: Create a Main class.

Step4: Add fallowing lines to it.

``import com.sun.speech.freetts.Voice;``
``import com.sun.speech.freetts.VoiceManager;``
``public class Main {``

	``public static void main(String[] args) {``
		``// TODO Auto-generated method stub``
		``VoiceManager vm = VoiceManager.getInstance();``
		``Voice voice = vm.getVoice("kevin");``
		``voice.setPitch(110.00f);``
		``voice.setRate(120.00f);``
		``voice.allocate();``
		``voice.speak("hello you have developed your first freetts program in java");``

	``}``

``}``

Step5: Add jar file to your project by downloading from : https://github.com/UProgramming/FreeTTS_Tutorial/blob/master/src/library/freetts.jar

For video tutorial see my youtube channnel....

👍 Best of luck......
