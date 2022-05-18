Welcome to the ContentResolver wiki!
MainActivity.kt에서 storagePermission = registerForActivityResult(ActivityResultContracts.RequestPermission()){//왜인지 모르겠지만 자꾸 no adapter attached skipping layout 에러 뜸.
            Log.d("GRANT", "ENTER")
            if(it){
                Log.d("GRANT", "SUCCESS")
                startProcess()
            }else{
                Log.d("GRANT", "fail")
                Toast.makeText(baseContext,
                "외부 저장소 권한을 승인해야 앱을 사용할 수 있습니다.",
                Toast.LENGTH_LONG).show()
                finish()
            }
        }
포기함.