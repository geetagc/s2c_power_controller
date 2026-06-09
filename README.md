module s2c_power_controller (

    input wire counter_pwr_req,
    input wire comparater_pwr_req,
    input wire interrupt_controller_pwr_req,
    input wire clock_mapper_pwr_req,
    input wire [2:0] serial_bus_pwr_req,
    input wire reset,
    input wire clk,
    input wire [1:0] slp_cmd,
    input wire counter_wakeup_interrupt,
    input wire external_ds_wakeup_interrupt,

    output wire clk_req,
    output reg slp_cmd_ack,
    output reg counter_pwr_out,
    output reg comparater_pwr_out,
    output reg interrupt_controller_pwr_out,
    output reg clock_mapper_pwr_out,
    output reg [2:0] serial_bus_pwr_out,
    output reg memory_pwr_out,
    output reg [1:0] sleep_mode,
    output reg [7:0] power_calculation_out

);
  
  // state encoding
typedef enum logic [1:0] {
    ACTIVE_REQ = 2'b00,
    SLEEP      = 2'b01,
    DREAM      = 2'b10,
    DEEP_SLEEP = 2'b11
} state_t;

state_t current_state, next_state;

// combined power request

wire any_pwr_req;

assign any_pwr_req =
        counter_pwr_req |
        comparater_pwr_req |
        interrupt_controller_pwr_req |
        clock_mapper_pwr_req;

// state Register

always @(*) begin
    if (reset) begin
        current_state <= ACTIVE_REQ;
    
  
  // default - OFF
counter_pwr_out              = 2'b00;
comparater_pwr_out           = 2'b00;
interrupt_controller_pwr_out = 1'b0;
clock_mapper_pwr_out         = 1'b0;
serial_bus_pwr_out           = 3'b000;
memory_pwr_out               = 1'b0;
    end
else
    current_state <= next_state;
end
  

// ----------------------
// next state logic
// ----------------------

always @(*) begin
    next_state = current_state;
    case (current_state)

    ACTIVE_REQ : begin
        if (slp_cmd == DREAM)
            next_state = DREAM;
        else if (slp_cmd == DEEP_SLEEP)
            next_state = DEEP_SLEEP;
        else if (!any_pwr_req)
            next_state = SLEEP;
    end

    SLEEP : begin
        if (slp_cmd == DREAM)
            next_state = DREAM;
        else if (slp_cmd == DEEP_SLEEP)
            next_state = DEEP_SLEEP;
        else if (any_pwr_req)
            next_state = ACTIVE_REQ;
    end

    DREAM : begin
      if (counter_wakeup_interrupt)
            next_state = SLEEP;
    end

    DEEP_SLEEP : begin
      if (external_ds_wakeup_interrupt)
            next_state = SLEEP;
    end

    default : next_state = ACTIVE_REQ;

    endcase
end


// ----------------------
// output power control logic
// ----------------------

always @(*) begin
    slp_cmd_ack = 0;
    case (current_state)

    ACTIVE_REQ : begin
        slp_cmd_ack = 0;
        sleep_mode  = ACTIVE_REQ;

        counter_pwr_out            = counter_pwr_req;
        comparater_pwr_out         = comparater_pwr_req;
        interrupt_controller_pwr_out = interrupt_controller_pwr_req;
        clock_mapper_pwr_out       = clock_mapper_pwr_req;
        serial_bus_pwr_out         = serial_bus_pwr_req;
        memory_pwr_out             = 1;
    end

    SLEEP : begin
        slp_cmd_ack = 0;
        sleep_mode  = SLEEP;

        // All OFF
        counter_pwr_out            = 2'b00;
        comparater_pwr_out         = 2'b00;
        interrupt_controller_pwr_out = 1'b0;
        clock_mapper_pwr_out       = 1'b0;
        serial_bus_pwr_out         = 3'b000;
        memory_pwr_out             = 1'b0;
    end
 
    DREAM : begin
        slp_cmd_ack = 1;
        sleep_mode  = DREAM;
      /* Specification based 
counter_pwr_out = counter_pwr_req;
comparater_pwr_out = comparater_pwr_req;
interrupt_controller_pwr_out = interrupt_controller_pwr_req;
clock_mapper_pwr_out = clock_mapper_pwr_req; */

// User defined
counter_pwr_out = 2'b00;
comparater_pwr_out = 2'b00;
interrupt_controller_pwr_out = 1'b0;
clock_mapper_pwr_out = 1'b0;
serial_bus_pwr_out = 3'b000;
memory_pwr_out = 1;
    end

DEEP_SLEEP: begin
    slp_cmd_ack <= 1;
    sleep_mode = DEEP_SLEEP;

// ALL OFF
counter_pwr_out = 2'b00;
comparater_pwr_out = 2'b00;
interrupt_controller_pwr_out = 1'b0;
clock_mapper_pwr_out = 1'b0;
serial_bus_pwr_out = 3'b000;
memory_pwr_out = 1'b0;
end
endcase
end
  
  // -----------------------
// Clock request logic
// -----------------------

assign clk_req = (next_state == ACTIVE_REQ);

always @(*) begin
    power_calculation_out = 8'd0;

    if (counter_pwr_out)
        power_calculation_out = power_calculation_out + 8'd1;
  if (comparater_pwr_out)
        power_calculation_out = power_calculation_out + 8'd1;

    if (interrupt_controller_pwr_out)
        power_calculation_out = power_calculation_out + 8'd1;

    if (clock_mapper_pwr_out)
        power_calculation_out = power_calculation_out + 8'd1;

    if (serial_bus_pwr_out[0])
        power_calculation_out = power_calculation_out + 8'd1;

    if (serial_bus_pwr_out[1])
        power_calculation_out = power_calculation_out + 8'd1;

    if (serial_bus_pwr_out[2])
        power_calculation_out = power_calculation_out + 8'd1;

    if (memory_pwr_out)
        power_calculation_out = power_calculation_out + 8'd1;
end

endmodule


  testbench:
  mailbox mb = new();
mailbox mb2 = new();

class common;
  static int num=5;
endclass

class pwr_tx;
  rand bit counter_pwr_req;
  rand bit comparater_pwr_req ;
  rand bit interrupt_controller_pwr_req ;
  rand bit clock_mapper_pwr_req ;
  rand bit [2:0]serial_bus_pwr_req  ;
  rand bit counter_wakeup_interrupt  ;
  rand bit external_ds_wakeup_interrupt;
  rand bit [1:0]slp_cmd;
  
  bit counter_pwr_out ;
  bit comparater_pwr_out ;
  bit interrupt_controller_pwr_out ;
  bit clock_mapper_pwr_out ;
  bit [2:0]serial_bus_pwr_out ;
  bit memory_pwr_out ;
  bit [7:0]power_calculation_out ;
  bit [1:0]sleep_mode;
endclass

class generator;
  pwr_tx tx;
  task run();
    repeat(common::num) begin
      tx=new();
      assert(tx.randomize());
      mb.put(tx);
    end
  endtask
endclass

interface pwr_if(input reg clk,rst);
  logic counter_pwr_req;
  logic comparater_pwr_req ;
  logic interrupt_controller_pwr_req ;
  logic clock_mapper_pwr_req ;
  logic [2:0]serial_bus_pwr_req  ;
  logic counter_wakeup_interrupt  ;
  logic external_ds_wakeup_interrupt;
  logic [1:0]slp_cmd;
  
  logic clk_req;
  logic slp_cmd_ack;
  logic  counter_pwr_out ;
  logic  comparater_pwr_out ;
  logic interrupt_controller_pwr_out ;
  logic clock_mapper_pwr_out ;
  logic [2:0]serial_bus_pwr_out ;
  logic memory_pwr_out ;
  logic [7:0]power_calculation_out ;
  logic [1:0]sleep_mode;
  
  clocking bfm_cb@(posedge clk);
    default input #0 output #1;
    output counter_pwr_req, comparater_pwr_req, interrupt_controller_pwr_req ,clock_mapper_pwr_req, serial_bus_pwr_req, counter_wakeup_interrupt ,external_ds_wakeup_interrupt, slp_cmd;
    input counter_pwr_out, comparater_pwr_out ,interrupt_controller_pwr_out ,clock_mapper_pwr_out ,serial_bus_pwr_out, memory_pwr_out, power_calculation_out ,sleep_mode;
  endclocking
  
  clocking mon_cb@(posedge clk);
    default input #0;
    input counter_pwr_req, comparater_pwr_req, interrupt_controller_pwr_req ,clock_mapper_pwr_req, serial_bus_pwr_req, counter_wakeup_interrupt ,external_ds_wakeup_interrupt, slp_cmd, counter_pwr_out, comparater_pwr_out ,interrupt_controller_pwr_out ,clock_mapper_pwr_out ,serial_bus_pwr_out, memory_pwr_out, power_calculation_out ,sleep_mode;
  endclocking
endinterface

class bfm;
  pwr_tx tx;
  virtual pwr_if vif;
  
  function new();
    vif=top.pif;
  endfunction
  
  task run();
    repeat(common::num) begin
      mb.get(tx);
      @(vif.bfm_cb);
      vif.bfm_cb.counter_pwr_req  <= tx.counter_pwr_req;
      vif.bfm_cb.comparater_pwr_req  <= tx.comparater_pwr_req;
      vif.bfm_cb.interrupt_controller_pwr_req  <= tx.interrupt_controller_pwr_req;
      vif.bfm_cb.clock_mapper_pwr_req  <= tx.clock_mapper_pwr_req;
      vif.bfm_cb.serial_bus_pwr_req  <= tx.serial_bus_pwr_req;
      vif.bfm_cb.counter_wakeup_interrupt  <= tx.counter_wakeup_interrupt;
      vif.bfm_cb.external_ds_wakeup_interrupt  <= tx.external_ds_wakeup_interrupt;
      vif.bfm_cb.slp_cmd <= tx.slp_cmd;
    end
  endtask
endclass

class monitor;
  pwr_tx tx;
  virtual pwr_if vif;
  
  function new();
    vif=top.pif;
  endfunction
  
  task run();
    repeat(common::num) begin
      tx=new();
      @(vif.mon_cb);
      
      tx.counter_pwr_out = vif.mon_cb.counter_pwr_out;
      tx.comparater_pwr_out = vif.mon_cb.comparater_pwr_out ;
      tx.interrupt_controller_pwr_out = vif.mon_cb.interrupt_controller_pwr_out ;
      tx.clock_mapper_pwr_out = vif.mon_cb.clock_mapper_pwr_out ;
      tx.serial_bus_pwr_out =  vif.mon_cb.serial_bus_pwr_out ;
      tx.memory_pwr_out = vif.mon_cb.memory_pwr_out ;
      tx.power_calculation_out = vif.mon_cb.power_calculation_out ;
      tx.sleep_mode = vif.mon_cb.sleep_mode;
      mb2.put(tx);
    end
  endtask
endclass

class scoreboard;
  pwr_tx tx;
  bit [7:0]expected;
  
  task run();
    repeat(common::num) begin
      mb2.get(tx);
      expected=0;
      
      if(tx.counter_pwr_out)  expected++;
      if(tx.comparater_pwr_out) expected++;
      if(tx.interrupt_controller_pwr_out)  expected++;
      if(tx.clock_mapper_pwr_out )      expected++;
      if(tx.serial_bus_pwr_out[0])      expected++;
      if(tx.serial_bus_pwr_out[1])      expected++;
      if(tx.serial_bus_pwr_out[2])      expected++;
      if(tx.memory_pwr_out )         expected++;
      
      if(expected == tx.power_calculation_out) begin
        $display("test passed");
        $display("expected=%b ,actual=%b",expected,tx.power_calculation_out);
        
      end
      
      else begin
        $display("test failed");
        $display("expected=%b ,actual=%b",expected,tx.power_calculation_out); 
      end
    end
  endtask
endclass


class agent;
  generator g;
  bfm b;
  monitor m;
  task run();
    g=new();
    b=new();
    m=new();
    fork
      g.run();
      b.run();
      m.run();
    join
  endtask
endclass

class environment;
  agent a;
  scoreboard s;
  task run();
    a=new();
    s=new();
    fork
      a.run();
      s.run();
    join
  endtask
endclass

module top;
  environment e;
  reg clk,rst;
  pwr_if pif(clk,rst);
  
  s2c_power_controller dut(.counter_pwr_req(pif.counter_pwr_req),
                           .comparater_pwr_req(pif.comparater_pwr_req),
                           .interrupt_controller_pwr_req(pif.interrupt_controller_pwr_req),
                           .clock_mapper_pwr_req(pif.clock_mapper_pwr_req),
                           .serial_bus_pwr_req(pif.serial_bus_pwr_req),
                           .reset(pif.rst),
                           .clk(pif.clk),
                           .slp_cmd(pif.slp_cmd),
                           .counter_wakeup_interrupt(pif.counter_wakeup_interrupt),
                           .external_ds_wakeup_interrupt(pif.external_ds_wakeup_interrupt),
                           .clk_req(pif.clk_req),
                           .slp_cmd_ack(pif.slp_cmd_ack),
                           .counter_pwr_out(pif.counter_pwr_out),
                           .comparater_pwr_out(pif.comparater_pwr_out),
                           .interrupt_controller_pwr_out(pif.interrupt_controller_pwr_out),
                           .clock_mapper_pwr_out(pif.clock_mapper_pwr_out),
                           .serial_bus_pwr_out(pif.serial_bus_pwr_out),
                           .memory_pwr_out(pif.memory_pwr_out),
                           .sleep_mode(pif.sleep_mode),
                           .power_calculation_out(pif.power_calculation_out));
  
  initial begin
    clk=0;
    forever #5 clk=~clk;
    end
  
  initial begin
    rst=1;
    reset_signals();
    repeat(2)@(posedge clk);
    rst=0;
    e=new();
    e.run();
  end
  
  task reset_signals();
    pif.counter_pwr_req = 0;
    pif.comparater_pwr_req =0;
    pif.interrupt_controller_pwr_req = 0;
    pif.clock_mapper_pwr_req = 0;
    pif.serial_bus_pwr_req = 0;
    pif.slp_cmd = 0;
    pif.counter_wakeup_interrupt = 0;
    pif.external_ds_wakeup_interrupt = 0;
  endtask
  
  initial begin
    #6000;
    $finish;
  end
  
  initial begin
    $dumpfile("dump.vcd");
    $dumpvars();
  end
 
                           
endmodule
  
