<mxfile host="app.diagrams.net" type="device">
  <diagram id="bazar-mada-shirlyn-er" name="Bazar Mada Shirlyn ER">
    <mxGraphModel dx="2000" dy="700" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="2100" pageHeight="700" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- TITULO -->
        <mxCell id="title" value="DIAGRAMA ENTIDAD-RELACION | BAZAR MADA SHIRLYN" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#243B53;fontSize=22;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="420" y="25" width="1080" height="45" as="geometry"/>
        </mxCell>

        <!-- ENTIDADES -->
        <mxCell id="cliente" value="CLIENTE" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="120" y="330" width="150" height="70" as="geometry"/>
        </mxCell>
        <mxCell id="venta" value="VENTA" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="660" y="330" width="150" height="70" as="geometry"/>
        </mxCell>
        <mxCell id="producto" value="PRODUCTO" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="1200" y="330" width="150" height="70" as="geometry"/>
        </mxCell>
        <mxCell id="proveedor" value="PROVEEDOR" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="1740" y="330" width="150" height="70" as="geometry"/>
        </mxCell>

        <!-- ENTIDAD ASOCIATIVA -->
        <mxCell id="detalle_venta" value="DETALLE_VENTA" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=15;" vertex="1" parent="1">
          <mxGeometry x="930" y="330" width="165" height="70" as="geometry"/>
        </mxCell>

        <!-- RELACIONES -->
        <mxCell id="realiza" value="REALIZA&lt;br&gt;(R1, R2)" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="400" y="333" width="110" height="65" as="geometry"/>
        </mxCell>
        <mxCell id="contiene" value="CONTIENE" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="825" y="337" width="90" height="58" as="geometry"/>
        </mxCell>
        <mxCell id="corresponde" value="CORRESPONDE" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1110" y="337" width="90" height="58" as="geometry"/>
        </mxCell>
        <mxCell id="suministra" value="SUMINISTRA&lt;br&gt;(R5, R6)" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="1450" y="333" width="130" height="65" as="geometry"/>
        </mxCell>

        <!-- ATRIBUTOS CLIENTE -->
        <mxCell id="cli_id" value="&lt;u&gt;id_cliente&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="75" y="205" width="110" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_id" edge="1" parent="1" source="cliente" target="cli_id" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="cli_nombre" value="nombre" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="210" y="205" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_nombre" edge="1" parent="1" source="cliente" target="cli_nombre" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- TELEFONO MULTIVALUADO -->
        <mxCell id="cli_telefono" value="telefono" style="shape=doubleEllipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="75" y="485" width="100" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_telefono" edge="1" parent="1" source="cliente" target="cli_telefono" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- DIRECCION COMPUESTA -->
        <mxCell id="cli_direccion" value="direccion" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="205" y="465" width="110" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_direccion" edge="1" parent="1" source="cliente" target="cli_direccion" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="cli_calle" value="calle" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="175" y="555" width="85" height="38" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_calle" edge="1" parent="1" source="cli_direccion" target="cli_calle" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="cli_ciudad" value="ciudad" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="275" y="555" width="85" height="38" as="geometry"/>
        </mxCell>
        <mxCell id="link_cli_ciudad" edge="1" parent="1" source="cli_direccion" target="cli_ciudad" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- ATRIBUTOS VENTA -->
        <mxCell id="ven_id" value="&lt;u&gt;id_venta&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="615" y="205" width="105" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_ven_id" edge="1" parent="1" source="venta" target="ven_id" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="ven_fecha" value="fecha" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="750" y="205" width="90" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_ven_fecha" edge="1" parent="1" source="venta" target="ven_fecha" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- TOTAL DERIVADO -->
        <mxCell id="ven_total" value="total" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;dashed=1;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="615" y="485" width="90" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_ven_total" edge="1" parent="1" source="venta" target="ven_total" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="ven_estado" value="estado" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="750" y="485" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_ven_estado" edge="1" parent="1" source="venta" target="ven_estado" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- ATRIBUTOS PRODUCTO -->
        <mxCell id="prod_id" value="&lt;u&gt;id_producto&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1150" y="205" width="115" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prod_id" edge="1" parent="1" source="producto" target="prod_id" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prod_nombre" value="nombre" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1295" y="205" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prod_nombre" edge="1" parent="1" source="producto" target="prod_nombre" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prod_precio" value="precio" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1150" y="485" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prod_precio" edge="1" parent="1" source="producto" target="prod_precio" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prod_stock" value="stock" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1295" y="485" width="90" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prod_stock" edge="1" parent="1" source="producto" target="prod_stock" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- ATRIBUTOS PROVEEDOR -->
        <mxCell id="prov_id" value="&lt;u&gt;id_proveedor&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1690" y="205" width="125" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prov_id" edge="1" parent="1" source="proveedor" target="prov_id" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prov_nombre" value="nombre" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1840" y="205" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prov_nombre" edge="1" parent="1" source="proveedor" target="prov_nombre" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prov_telefono" value="telefono" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1690" y="485" width="100" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prov_telefono" edge="1" parent="1" source="proveedor" target="prov_telefono" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="prov_direccion" value="direccion" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1830" y="485" width="110" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_prov_direccion" edge="1" parent="1" source="proveedor" target="prov_direccion" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- ATRIBUTOS DETALLE_VENTA -->
        <mxCell id="detalle_cantidad" value="cantidad" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="925" y="465" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_detalle_cantidad" edge="1" parent="1" source="detalle_venta" target="detalle_cantidad" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="detalle_subtotal" value="subtotal" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1040" y="465" width="95" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_detalle_subtotal" edge="1" parent="1" source="detalle_venta" target="detalle_subtotal" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- CONEXIONES CLIENTE-VENTA -->
        <mxCell id="rel_cliente_realiza" edge="1" parent="1" source="cliente" target="realiza" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_realiza_venta" edge="1" parent="1" source="realiza" target="venta" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- CONEXIONES VENTA-DETALLE-PRODUCTO -->
        <mxCell id="rel_venta_contiene" edge="1" parent="1" source="venta" target="contiene" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_contiene_detalle" edge="1" parent="1" source="contiene" target="detalle_venta" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_detalle_corresponde" edge="1" parent="1" source="detalle_venta" target="corresponde" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_corresponde_producto" edge="1" parent="1" source="corresponde" target="producto" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- CONEXIONES PRODUCTO-PROVEEDOR -->
        <mxCell id="rel_producto_suministra" edge="1" parent="1" source="producto" target="suministra" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_suministra_proveedor" edge="1" parent="1" source="suministra" target="proveedor" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- CARDINALIDADES CLIENTE-VENTA -->
        <mxCell id="c1" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="350" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c2" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="570" y="305" width="25" height="25" as="geometry"/>
        </mxCell>

        <!-- CARDINALIDADES VENTA-DETALLE-PRODUCTO -->
        <mxCell id="c3" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="805" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c4" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="915" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c7" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1090" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c8" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1190" y="305" width="25" height="25" as="geometry"/>
        </mxCell>

        <!-- CARDINALIDADES PRODUCTO-PROVEEDOR -->
        <mxCell id="c5" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1400" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c6" value="M" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1615" y="305" width="25" height="25" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
