Code Igniter Installation Set Up
***
* Download CI
* Copy index.html (from application folder into root folder)
* Edit ht access file with these contents
`<IfModule mod_rewrite.c>`

`#   For security reasons, Option followsymlinks cannot be overridden.`
`#   Options +FollowSymLinks`
    `Options +SymLinksIfOwnerMatch`
    `RewriteEngine on`

    `# Send request via index.php`
    `RewriteCond %{REQUEST_FILENAME} !-f`
    `RewriteCond %{REQUEST_FILENAME} !-d`
    `RewriteRule ^(.*)$ index.php/ [L]`

`</IfModule>`

* Set base_url in application->config->cinfig.php and remove index.php from $config['index_page']='index.php';
* Configure database.php in application->config->database.php with your database credintials
* Create controller ,Models and views
 Sample Code for Admin Login
***
1.Contoller login.php


	function __construct()
	{
		parent::__construct();
		parent::__construct();
		$this->load->helper('url_helper');
		$this->load->library('session');
		$this->load->library('pagination');
		$this->load->helper(array(
			'form',
			'url'
		));
		$this->load->library(array(
			'session',
			'form_validation'
		));
		$this->load->model('login_model');
	}

	function index()
	{
		$this->load->view('admin/login');
	}

	function login()
	{
		$username = $this->input->post('username');
		$password = $this->input->post('password');
		$this->form_validation->set_rules('username', 'username', 'trim|required');
		$this->form_validation->set_rules('password', 'password', 'trim|required');
		if ($this->form_validation->run() == TRUE)
		{
			if ($user = $this->login_model->get_user_login($username, $password))
			{
				$data = array(
					'id' => $user['id'],
					'username' => $user['email'],
					'status' => 1,
					'logged_in' => TRUE,
					'url' => 'admin/dashboard',
				);
				$this->session->set_userdata($data);
				redirect($this->session->userdata('url'));
			}
			else
			{
				$this->session->set_flashdata('flashError', 'Username / Password combination does not match');
				redirect('admin/login');
			}
		}
		else
		{
			$data['subview'] = $this->load->view('admin/login', NULL, TRUE);
			$this->load->view('admin/login', $data);
		}
	}


	function logout()
	{
		$this->session->unset_userdata('id');
		$this->session->unset_userdata('username');
		$this->session->unset_userdata('status');
		$this->session->unset_userdata('logged_in');
		$this->session->unset_userdata('url');
		$this->session->sess_destroy();
		redirect('admin/login');
	}
2.Model login_model.php

   function __construct() 
    {
        $this->load->database();
    }

    function get_user_login($username, $password)
    {	
        $query = $this->db->get_where('tbl_admin',
		array('email' => $username, 
		'password' => md5($password)));    
		
        //return $query->num_rows();
        return $query->row_array();
     }

     function logout() {
        $this->session->sess_destroy();
     }

     function loggedin() {
        return (bool) $this->session->userdata('loggedin');
    }
3.view  login.php
`<!DOCTYPE html>`
`<html>`
`<head>`
`<meta name="" content="width=device-width, initial-scale=1">`
`</head>`
`<body>`
`<form class="modal-content animate" method="post" action="login/login">`
   `<center>`
      `<h3>Admin Login</h3>`
   `</center>`
   `<div class="container">`
      `<label for="uname"><b>Username</b></label>`
      `<input type="text" name="username" placeholder="Enter Username" name="uname" required>`
      `<label for="psw"><b>Password</b></label>`
      `<input type="password" name="password" placeholder="Enter Password" name="psw" required>`
      `<button type="submit">Login</button>`
   `</div>`
`</form>`
`</body>`
`</html>`

4.Dashboard dashboard.php

    i.Controller

     function __construct() {

        parent::__construct();

    }

	 function index()
	{
		
		
		$this->load->view('admin/dashboard');
	}

     ii. view dashboard.php

     ii. login/logout  -> Logout

/*----------------Thank You-------------------------*/