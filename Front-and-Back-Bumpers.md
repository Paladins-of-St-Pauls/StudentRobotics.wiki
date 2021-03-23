You can test if the front or back bumpers are pressed:

    def front_bumper():
        return R.ruggeduinos[0].digital_read(2)
    
    def back_bumper():
        return R.ruggeduinos[0].digital_read(3)