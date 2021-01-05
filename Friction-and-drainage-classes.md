**Structure of a custom drainage class:**
* __init__(self,variables,model)
* update_water_pressure(self)
* step(self)
* getDictionary(self, init=False)


**Structure of a custom friction class:**
* __init__(self,variables,model)
* update_friction_coefficient(self)
* update_lateral_drag(self)
* step(self)
* getDictionary(self, init=False)
