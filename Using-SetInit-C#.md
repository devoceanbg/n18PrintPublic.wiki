`   public class ops
{
	[DllImport("FcrDLLWin32.dll")]
	static extern bool SetInit(byte[] iniSettings, int len);
	public void func()
	{
			iniString = @"[General]
							Model=**{0}**
							SubModel=**{1}**
							UseWin1251 = 1
							ReceiptMode = 1
							MakeZeroReceipt = 1
							PrintZeroPriced = 1
							UseTextNotRegister = 1
							DelayAfterRcv = 25

							[COM]
							ComPort = **{2}**
							ComSpeed = 115200
							Binary = 1
							ByteSize = 8
							Parity = 0
							StopBits = 0

							[Log]
							LogMode = 2";
			byte[] ini = new byte[8196];
			ini = this.useEnc.GetBytes(resultIniString);
			bool res = this.dDLLImport.SetInit(ini, ini.Length);

	}
}



`