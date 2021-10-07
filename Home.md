Welcome to the atomcam_tools wiki!

- atomcam memo  
脱獄に必要な情報  
Test.tarだとassisが起動されてしまうのでwatchdogにfeedしないと再起動してしまうのを解決する必要がある  
→おとなしくmtdを書き換えてしまう？  
→feedを自前で実装する ？  

→　factory_t31_ZMC6tiIDQN (uImage+必要ならramfs)をSDカードに置いておくと無条件でここから起動できることがわかりました。
CMDLINEとしてUBOOT埋め込みのが渡されてしまいますが、embedded cmdline + ignore firmware parameterで独自fsマウントして完全独立起動できます。