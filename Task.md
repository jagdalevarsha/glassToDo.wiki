# Organization 
BluetoothForAndroid1/ - The app that you will install on mobile dvice
BluetoothConnectThreadForGlass1/ - A test app to check Glass Bluetooth pairing with BluetoothforAndroid1 running device
SingleTaskActivity.java - Contains the modification till now, an attempt to merge BluetoothConnectThreadForGlass1 in the existing Todo App

#Issue
I'm able to establish connect, but have to add methods to transfer data.
http://stackoverflow.com/questions/29903551/android-bluetooth-transfer-to-glass-using-rfcomm

Sample Code you can refer
Check out the sample Bluetooth Chat -
http://developer.android.com/samples/BluetoothChat/src/com.example.android.bluetoothchat/BluetoothChatFragment.html
and
http://developer.android.com/samples/BluetoothChat/src/com.example.android.bluetoothchat/BluetoothChatService.html

especially the write() method used, which will publish data to outStream on one end, and received from other end