Information on prefab definitions

## Vehicles


### RailVehicle

    <Prefab xsi:type="RailVehicle" Id="EMDSD9" Hidden="true">
      <ToolWindow Id="Railway" />
      <Class Id="Rail" />
      <ToolIcon />
      <!-- exported at 0.01 -->
      <Power>8000</Power>
      <!-- 1750 -->
      <Weight>155</Weight>
      <MaxSpeed>105</MaxSpeed>
      <Cost>50000</Cost>
      <CostPerMonth>5000</CostPerMonth>
      <CostInDepot>0.25</CostInDepot>
      <CostInStation>0.5</CostInStation>
      <FrontWheel Coupler="Default">
        <Position x="0.0000" y="0.0000" z="0.6064" />
        <Connection x="0.0000" y="0.1197" z="0.4442" />
        <Padding>0.1000</Padding>
        <Mesh Id="EMDSD9Trucks" />
        <Mesh Id="Connector" Type="Connector" />
      </FrontWheel>
      <RearWheel Coupler="Default">
        <Position x="0.0000" y="0.0000" z="-0.6130" />
        <Connection x="0.0000" y="0.1197" z="-0.4331" />
        <Padding>0.1000</Padding>
        <Mesh Id="EMDSD9Trucks" />
        <Mesh Id="Connector" Type="Connector" />
      </RearWheel>
      <Visualizers />
      <Bounds>
        <Center x="0.0000" y="0.2752" z="0.0113" />
        <Size x="0.3944" y="0.5912" z="2.0670" />
      </Bounds>
      <Cargos />
      <LoadSpeed>5</LoadSpeed>
      <Mesh>
        <Path>Vehicles\Meshes\emd_sd9.obj</Path>
        <Scale>0.5</Scale>
        <SmoothAngle>50</SmoothAngle>
        <Material Id="EMDSD9" />
      </Mesh>
      <Visualizers>
        <Visualizer Shadows="false">
          <Mesh Id="EMDSD9Details" />
          <Transform>
            <Position x="0.0000" y="0.0000" z="0.0000" />
            <Rotation x="0.0000" y="0.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
        </Visualizer>
      </Visualizers>
      <Sound Id="DieselEarlyLargeIdle" Activity="Idle" />
      <Sound Id="SelectLocomotive" Activity="Select" />
      <Sound Id="DieselEarlyLargeAccelerating" Activity="Accelerating" />
      <Sound Id="DieselEarlyLargeDecelerating" Activity="Decelerating" />
      <Sound Id="DieselEarlyLargeDriving" Activity="Active" />
      <Sound Id="DieselEarlyLargeHorn" Activity="Horn" />
    </Prefab>

### RailWagon

    <Prefab xsi:type="RailWagon" Id="WagonGoods">
      <Class Id="Rail" />
      <Weight>8</Weight>
      <Cost>4000</Cost>
      <CostPerMonth>400</CostPerMonth>
      <CostInDepot>0.25</CostInDepot>
      <CostInStation>0.5</CostInStation>
      <FrontWheel>
        <Position x="0.0000" y="0.0000" z="0.5000" />
        <Connection x="0.0000" y="0.0754" z="0.2565" />
        <Padding>0.1000</Padding>
        <Mesh Id="WagonFrameTrucks" />
        <Mesh Id="Connector" Type="Connector" />
      </FrontWheel>
      <RearWheel>
        <Position x="0.0000" y="0.0000" z="-0.5000" />
        <Connection x="0.0000" y="0.0781" z="-0.2608" />
        <Padding>0.1000</Padding>
        <Mesh Id="WagonFrameTrucks" />
        <Mesh Id="Connector" Type="Connector" />
      </RearWheel>
      <Cargos>
        <Cargo Id="Goods" Quantity="40" />
      </Cargos>
      <Visualizers>
        <Visualizer>
          <Cargo Id="Goods" />
          <Cargo Id="Electronics" />
          <Mesh Id="CargoGoods" />
          <Transform>
            <Position x="0.0000" y="0.1794" z="0.0000" />
            <Rotation x="0.0000" y="180.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
        </Visualizer>
        <Visualizer>
          <Mesh Id="WagonHeadstock1" />
          <Transform>
            <Position x="-0.0883" y="0.1420" z="0.7480" />
            <Rotation x="0.0000" y="0.0000" z="0.0000" />
            <Scale x="1.0000" y="1.0000" z="1.0000" />
          </Transform>
          <Transform>
            <Position x="0.0870" y="0.1420" z="0.7480" />
            <Rotation x="0.0000" y="0.0000" z="0.0000" />
            <Scale x="1.0000" y="1.0000" z="1.0000" />
          </Transform>
          <Transform>
            <Position x="-0.0870" y="0.1420" z="-0.7480" />
            <Rotation x="0.0000" y="180.0000" z="0.0000" />
            <Scale x="1.0000" y="1.0000" z="1.0000" />
          </Transform>
          <Transform>
            <Position x="0.0906" y="0.1420" z="-0.7480" />
            <Rotation x="0.0000" y="180.0000" z="0.0000" />
            <Scale x="1.0000" y="1.0000" z="1.0000" />
          </Transform>
        </Visualizer>
      </Visualizers>
      <Bounds>
        <Center x="0.0000" y="0.2472" z="0.0277" />
        <Size x="0.3322" y="0.4944" z="1.5680" />
      </Bounds>
      <Mesh Id="WagonFrame" />
      <Power>0</Power>
      <MaxSpeed>120</MaxSpeed>
      <LoadSpeed>5</LoadSpeed>
      <Sound Id="RailClacksSlow" Activity="ClackSlow" />
      <Sound Id="RailClacksMedium" Activity="ClackMedium" />
      <Sound Id="RailClacksFast" Activity="ClackFast" />
    </Prefab>

### RoadVehicle

### RoadTrailer

    <Prefab xsi:type="RoadVehicle" Id="TruckGoods" Hidden="true">
      <ToolWindow Id="Roadway" />
      <Class Id="Road" />
      <ToolIcon />
      <!-- exported at 0.01 -->
      <Power>500</Power>
      <Weight>10</Weight>
      <MaxSpeed>80</MaxSpeed>
      <Cost>5000</Cost>
      <CostPerMonth>500</CostPerMonth>
      <CostInDepot>0.25</CostInDepot>
      <CostInStation>0.5</CostInStation>
      <FrontWheel RotateConnector="false" Coupler="None">
        <Position x="0.0000" y="0.0000" z="0.4685" />
        <Connection x="0.0000" y="0.0000" z="0.1950" />
        <Padding>0.0000</Padding>
      </FrontWheel>
      <RearWheel RotateConnector="false" Coupler="Gooseneck">
        <Connection x="0.0000" y="0.1424" z="-0.1918" />
        <Distance>0.25</Distance>
        <Position x="0.0000" y="0.0000" z="-0.4530" />
        <Padding>0.0000</Padding>
      </RearWheel>
      <Bounds>
        <Center x="0.0000" y="0.2547" z="0.0000" />
        <Size x="0.4455" y="0.5094" z="1.3599" />
      </Bounds>
      <Cargos>
        <Cargo Id="Goods" Quantity="20" />
      </Cargos>
      <Visualizers>
        <Visualizer Animation="Steering">
          <Mesh Id="TruckWheelFront" />
          <Transform>
            <Position x="0.1537" y="0.0730" z="0.4718" />
            <Rotation x="90.0000" y="0.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
          <Transform>
            <Position x="-0.1537" y="0.0730" z="0.4718" />
            <Rotation x="90.0000" y="180.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
        </Visualizer>
        <Visualizer>
          <Mesh Id="TruckWheelRear" />
          <Transform>
            <Position x="-0.1396" y="0.0730" z="-0.1497" />
            <Rotation x="90.0000" y="180.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
          <Transform>
            <Position x="-0.1396" y="0.0730" z="-0.3589" />
            <Rotation x="90.0000" y="180.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
          <Transform>
            <Position x="0.1396" y="0.0730" z="-0.3589" />
            <Rotation x="-90.0000" y="0.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
          <Transform>
            <Position x="0.1396" y="0.0730" z="-0.1497" />
            <Rotation x="-90.0000" y="0.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
        </Visualizer>
        <Visualizer>
          <Cargo Id="Goods" />
          <Mesh Id="CargoGoodsShort" />
          <Transform>
            <Position x="0.0000" y="0.1944" z="-0.1297" />
            <Rotation x="0.0000" y="180.0000" z="0.0000" />
            <Scale x="0.5000" y="0.5000" z="0.5000" />
          </Transform>
        </Visualizer>
      </Visualizers>
      <LoadSpeed>5</LoadSpeed>
      <Mesh Id="TruckFrameSmall" />
      <Sound Id="TruckIdle" Activity="Idle" />
      <Sound Id="SelectTruck" Activity="Select" />
      <Sound Id="TruckAccelerating" Activity="Accelerating" />
      <Sound Id="TruckDecelerating" Activity="Decelerating" />
      <Sound Id="TruckDriving" Activity="Active" />
    </Prefab>

## Signals

### SignalBlock

## Splines

### Spline

### Tunnel

### Bridge

## CityRoad